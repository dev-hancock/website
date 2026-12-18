# Hancock Software Solutions

Extract the entire ZIP. For an immediate preview, open dist/index.html in a browser.
All images and fonts are local. No server or packages are needed for this preview.

## Edit on Windows

Use Node.js 24.24 or newer in the 24.x line. In PowerShell in the extracted folder run

    npm ci
    npm run dev

Open the address printed in the terminal (normally http://localhost:4321).
Save an edit in src/content and the development site will refresh.
Stop with Ctrl+C. If PowerShell blocks npm.ps1, use npm.cmd instead of npm.

## Files

- src/content/home.md controls the hero and title.
- services.md, industries.md and approach.md use YAML lists between the dashed lines. Keep the indentation and quote values containing a colon followed by a space.
- about.md, contact.md and privacy.md use ordinary Markdown below the title.
- src/company.json holds company details and the email link.
- src/layouts/Site.astro contains the shared wordmark, navigation and footer.
- public/site.css controls the colours, typography and responsive layout.
- public contains the illustrative controller, favicon, fonts and font licences.

## Build and deploy

    npm run build
    npm run preview

The build replaces dist. Never edit dist directly. Upload the contents of dist to a static web root. Serve index.html as the directory default and preserve privacy.html. No Node process is needed in production. To refresh the offline preview, rerun the build.

## Before publishing

Review the proposed services, commercial process, email address and registered office.
The privacy page is a draft. Confirm actual lawful bases, mailbox and server log retention periods, hosting and email providers, international transfers and safeguards if applicable, and any cookies set by your hosting platform. Update the notice accordingly. Check whether VAT or other trading disclosures apply. The site itself uses no analytics, client-side scripts or contact form. Contact links use the visitor's email app.
