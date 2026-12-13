# Pi-hole blocklists

Deduplicated and cleaned blocklists, split alphabetically. 10,326,361 entries, built 13 December 2026.

Generated automatically. Edits here are overwritten by the next build.

## Subscribing

Add the lists you want under Settings, Lists in the Pi-hole admin interface.
Each file is a separate adlist, so Pi-hole only re-downloads the ones that changed.

To add them all, `lists.txt` holds every URL below, one per line and nothing else,
ready to paste or to feed to the API:

    https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/lists.txt

| List | Entries | URL |
| --- | ---: | --- |
| 0-9 | 467,480 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/0-9.txt |
| a | 832,023 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/a.txt |
| b | 654,316 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/b.txt |
| c | 710,076 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/c.txt |
| d | 389,864 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/d.txt |
| e | 324,792 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/e.txt |
| f | 451,861 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/f.txt |
| g | 351,284 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/g.txt |
| h | 381,321 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/h.txt |
| i | 231,537 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/i.txt |
| j | 172,263 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/j.txt |
| k | 175,615 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/k.txt |
| l | 333,260 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/l.txt |
| m | 565,250 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/m.txt |
| n | 277,588 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/n.txt |
| o | 195,698 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/o.txt |
| other | 0 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/other.txt |
| p | 585,400 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/p.txt |
| q | 61,128 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/q.txt |
| r | 247,035 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/r.txt |
| s | 936,670 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/s.txt |
| t | 495,060 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/t.txt |
| u | 142,194 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/u.txt |
| v | 215,510 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/v.txt |
| w | 766,346 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/w.txt |
| x | 172,227 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/x.txt |
| y | 104,018 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/y.txt |
| z | 86,545 | https://raw.githubusercontent.com/dmetzler1988-org/pi-hole-lists/main/z.txt |

## What is in them

Plain domains, one per line, lowercased and punycoded.
Entries written `||example.com^` are Adblock Plus anchors, which Pi-hole
matches against a domain and all of its subdomains. A domain an anchor
already covers is left out rather than listed twice.

See `summary.json` for the per-list counts.
