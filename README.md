# Lab 1 – Periodic Video Capture & Automated Data Transfer

## Partner Roles

Since this lab was completed **solo** as I did not have a partner, both the sender and receiver roles were run on the **same laptop** using localhost.

| Role | Person | Device |
|------|--------|--------|
| Sender | Zohaib Salman | Laptop A (this laptop) |
| Receiver | Zohaib Salman | Laptop B (same laptop, different terminal) |

---

## Receiver IP Address

**127.0.0.1** (localhost)

Since both sides ran on the same machine, `127.0.0.1` was used as the receiver IP address in `sender.py` instead of a separate laptop's IPv4 address.

---

## Did the Automated System Work?

**Yes.** The full pipeline ran automatically without manual intervention:

1. `recorder.py` captured a 10-second video clip using the webcam
2. The clip was saved to the `videos/` folder
3. `sender.py` detected the new file and transferred it to the receiver
4. `receiver.py` saved the file to `received_videos/`
5. The sender received an `OK` confirmation and deleted the local copy
6. The cycle repeated every 2 minutes

---

## Were Videos Deleted Only After Confirmation?

**Yes.** In `sender.py`, the local file is only removed after the receiver sends back a `b"OK"` response:

```python
if response == b"OK":
    print(f"Transfer confirmed: {filename}")
    os.remove(filepath)
    print(f"Deleted local file: {filename}")
```

If no confirmation is received, the file is kept and retried on the next cycle.

---

## Problems & Fixes

| Problem | Fix |
|--------|-----|
| `cd Desktop` not found in CMD | Desktop was located under `OneDrive\Desktop` due to OneDrive sync. Used `cd "OneDrive\Desktop\Large Data Transfer Lab"` instead |
| Folder name has spaces | Wrapped the path in quotes: `cd "OneDrive\Desktop\Large Data Transfer Lab"` |

---

## Screenshots

### Laptop A
![Laptop A Results](<laptop A screenshot-1.png>)

### Laptop B
![Laptop B Results](<laptop B screenshot-1.png>)

