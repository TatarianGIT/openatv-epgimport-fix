# openatv-epgimport-fix

```bash
bashcat > /etc/epgimport/fix_epg_sources.py << 'PYEOF'
# -*- coding: utf-8 -*-
import xml.etree.ElementTree as ET
import subprocess, re, os, sys

CONFIG = '/etc/enigma2/e2m3u2bouquet/config.xml'
FIXDIR = '/etc/epgimport/fixed'
LOG = '/tmp/fix_epg.log'

def safe_name(name):
    n = name.strip().lower()
    n = re.sub(r'[^a-z0-9]+', '_', n)
    return n.strip('_')

def log(msg):
    with open(LOG, 'a') as f:
        f.write(msg + "\n")
    print(msg)

def main():
    if not os.path.isdir(FIXDIR):
        os.makedirs(FIXDIR)

    log("=== fix_epg_sources start ===")

    tree = ET.parse(CONFIG)
    root = tree.getroot()

    for supplier in root.findall('supplier'):
        name_elem = supplier.find('name')
        epgurl_elem = supplier.find('epgurl')
        enabled_elem = supplier.find('enabled')

        if name_elem is None or epgurl_elem is None:
            continue
        if enabled_elem is not None and enabled_elem.text == '0':
            log("Provider %s wylaczony, pomijam" % name_elem.text)
            continue

        provider_name = name_elem.text.strip() if name_elem.text else ''
        epg_url = epgurl_elem.text.strip() if epgurl_elem.text else ''

        if not provider_name or not epg_url:
            log("Brak nazwy lub epgurl, pomijam wpis")
            continue

        safe = safe_name(provider_name)
        sources_file = '/etc/epgimport/suls_iptv_%s.sources.xml' % safe
        local_epg_file = os.path.join(FIXDIR, '%s.xml' % safe)
        tmp_file = local_epg_file + '.tmp'

        log("Provider: %s (safe=%s)" % (provider_name, safe))
        log("  EPG URL: %s" % epg_url)

        rc = subprocess.call(['wget', '-q', '-O', tmp_file, epg_url])

        if rc != 0 or not os.path.isfile(tmp_file) or os.path.getsize(tmp_file) == 0:
            log("  BLAD: pobieranie nie powiodlo sie (rc=%s)" % rc)
            if os.path.isfile(tmp_file):
                os.remove(tmp_file)
            continue

        with open(tmp_file, 'rb') as f:
            content = f.read()
        content = content.replace('<category></category>', '<category>Inne</category>')
        with open(local_epg_file, 'wb') as f:
            f.write(content)
        os.remove(tmp_file)

        log("  OK, zapisano %s (%d bajtow)" % (local_epg_file, len(content)))

        if not os.path.isfile(sources_file):
            log("  UWAGA: nie znaleziono %s" % sources_file)
            continue

        with open(sources_file, 'r') as f:
            src_content = f.read()

        new_url_tag = '<url><![CDATA[%s]]></url>' % local_epg_file
        new_content = re.sub(r'<url><!\[CDATA\[.*?\]\]></url>', new_url_tag, src_content)

        if new_content != src_content:
            with open(sources_file, 'w') as f:
                f.write(new_content)
            log("  Podmieniono URL w %s" % sources_file)
        else:
            log("  URL juz byl poprawny lub nie znaleziono wzorca w %s" % sources_file)

    log("=== fix_epg_sources koniec ===\n")

if __name__ == '__main__':
    main()
PYEOF

chmod +x /etc/epgimport/fix_epg_sources.py
```

Test ręczny:
```bash
bashpython /etc/epgimport/fix_epg_sources.py
cat /tmp/fix_epg.log
grep url /etc/epgimport/suls_iptv_iptve2.sources.xml
```

Cron
```bash
bashcrontab -e
```

```bash
0 */4 * * * python /etc/epgimport/fix_epg_sources.py >> /tmp/fix_epg_cron.log 2>&1
```
