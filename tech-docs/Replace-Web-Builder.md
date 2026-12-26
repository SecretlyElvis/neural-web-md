Yes—you can replace the Website Builder output by uploading your custom homepage through SFTP. You do not need to delete the domain, hosting package, or Website Builder service first.

Network Solutions supports both Website Builder and independently uploaded websites through FTP/SFTP. [networksolutions.com](https://www.networksolutions.com/help/article/getting-started-with-web-hosting?utm_source=chatgpt.com)

## Safe replacement procedure

1. Log in to Network Solutions.
2. Go to **Websites & Hosting → Manage** beside the Basic Unix hosting package.
3. Open **SFTP Account Manager** and record the SFTP host, username, password and port shown there.
4. Connect using an SFTP client such as Cyberduck, FileZilla or Transmit.
5. Locate the primary domain’s document root. Network Solutions commonly uses `public_html`, but confirm the folder shown for `neuralessence.com`. [networksolutions.com](https://www.networksolutions.com/help/article/pbns-file-management-how-to-delete-files-and-folders-using-file-manager?utm_source=chatgpt.com)
6. Download the existing web files to a local backup before changing anything.
7. Upload the *contents* of your local `homepage/` directory into the remote document root:

```text
Remote web root
├── index.html
├── styles.css
└── assets/
    ├── pure-symbol-glass.png
    ├── wireframes.svg
    └── ...
```

Do not upload the `homepage` folder itself, or the site would appear at `/homepage/`.

8. Visit `https://neuralessence.com/` and force-refresh with `Cmd+Shift+R`.

Network Solutions specifically recommends backing up before deleting files because deletion through File Manager or FTP is permanent. [networksolutions.com](https://www.networksolutions.com/help/article/pbns-file-management-how-to-delete-files-and-folders-using-file-manager?utm_source=chatgpt.com)

## Important checks

Before uploading, check whether the remote root contains an `index.php` or another higher-priority index file. If so, rename it to something like:

```text
index-builder-backup.html
```

rather than deleting it immediately.

You can leave Website Builder installed for now, but avoid opening it and clicking **Publish** after the SFTP cutover, because it may regenerate its own version of the site. There is no need to cancel the service until the new site has been tested successfully and you have confirmed the billing implications.

Later, the Gallery will be deployed separately:

```text
publish/gallery/* → remote public_html/gallery/
```

This process changes only web files. It does not alter your domain DNS or Proton Mail MX records.
