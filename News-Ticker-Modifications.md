# News Ticker Modifications

There are two ways to control the AIM “News”/“Headlines” ticker:

1) **Modify the client binary** to point at your own headlines URL  
2) **Don’t modify the client** and instead redirect the original hostname to your server, then serve the expected file format

---

## Option A — Modify the Client (Binary Ninja + Python)

> ⚠️ Notes:
> - The string address and exact bytes can vary by client version/build.  
> - Always back up your original executable before patching.  
> - The example below writes a UTF-16 string of equal length (with padding) at a fixed address.

Using **Binary Ninja** with a small Python helper:

```python
from binaryninja import *

def modify_headlines_url(bv):
    old_url = "http://headlines.aim.aol.com/aim/headlines.html"
    new_url = "http://10.0.3.9/headlines.html"
    
    old_full = "- Last Updated:/" + old_url
    new_full = "- Last Updated:/" + new_url
    
    utf16_data = bytearray()
    for c in new_full:
        utf16_data.append(ord(c))
        utf16_data.append(0)
        
    # Padding to soften the fall from grace
    original_length = len(old_full) * 2  # 63 bytes (UTF-16 encoding doubles the length)
    while len(utf16_data) < original_length:
        utf16_data.append(0)
        utf16_data.append(0)
        
    # Write
    start_addr = 0x12aa1732
    bv.write(start_addr, utf16_data)

bv = get_current_view()

# Apply the modification
modify_headlines_url(bv)
```

**What this does**
- Replaces the embedded UTF-16 string that includes the default headlines URL with your own (e.g., `http://10.0.3.9/headlines.html`)  
- Keeps the original byte length by padding, minimizing side effects

**After patching**
- Host your custom `headlines.html` at the URL you chose in `new_url`

---

## Option B — Don’t Modify the Client (Hosts/DNS + Web File)

If you’d rather not patch binaries:

1. **Redirect the hostname** the client expects to your server (e.g., via hosts file, Pi-hole, or dnsmasq):  
   - Map `headlines.aim.aol.com` → your web server IP

2. **Serve the expected file** at the original path:  
   - URL must resolve to: `/aim/headlines.html`

Example `headlines.html` content (key=value pairs):

```
Title=MyNews
Section=News
Subsection=World
Headline=Floods, Landslides Sweep Europe, Killing Dozens
URL=http://aolsvc.news.aol.com/incoming.adp?cat=&amp;type=article&amp;id=20050824070309990003&amp;pid=
Headline=Britain Publishes Extremism Criteria
URL=http://aolsvc.news.aol.com/incoming.adp?cat=&amp;type=article&amp;id=20050824125009990016&amp;pid=
Headline=Fund Abruptly Halts AIDS Money to Uganda
URL=http://aolsvc.news.aol.com/incoming.adp?cat=&amp;type=article&amp;id=20050824142909990007&amp;pid=
```

**Minimal Nginx example**

```nginx
server {
    listen 80;
    server_name headlines.aim.aol.com;

    location /aim/ {
        root /var/www/aim;   # /var/www/aim/aim/headlines.html
        default_type text/plain;
    }
}
```

Create the file at `/var/www/aim/aim/headlines.html`.

---

## BYOWP (“Bring Your Own Web Page”)

Retro AIM Server **does not** host these web pages.  
If you point clients at `headlines.aim.aol.com` (or any custom URL), you are responsible for serving the content yourself (static file, Nginx/Apache, etc.).

---

## Troubleshooting

- **No headlines appear**: confirm the URL path is exactly `/aim/headlines.html` and that the response is plain text, not HTML.  
- **Patched client doesn’t pick up URL**: verify the patch address and ensure the UTF-16 string length isn’t shorter than the original.  
- **Mixed content / TLS**: most classic clients expect plain HTTP; avoid HTTPS unless you know the client supports it.

---

## Contribute

If you have verified offsets for other client versions, alternate formats, or improved server configs, please add them here.