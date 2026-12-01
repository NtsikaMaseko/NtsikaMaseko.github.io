# Portfolio — version 1.1

## Preview and publish
Extract the ZIP; double-click index.html. Review before publishing. In GitHub Code > Add file > Upload files, upload the contents (not ZIP or containing folder) and commit to main. Existing files with the same names are replaced. Keep the previous ZIP as backup. No paid services required.

## Edit
Open content.js in GitHub, click the pencil, edit the text inside quotes, and commit. Preserve commas and field names. Use curly apostrophes or escape straight apostrophes with a backslash. Preview locally first if possible. All pages share this content file. No visual CMS is installed.

## Images and documents
Upload public-approved assets into images/ or documents/ in the repository (drag a folder containing files, or create a folder using a new file path). Use relative paths and exact case. Example optional project property:

    cover: {src: 'images/cei.jpg', alt: 'Greenhouse at CEI', caption: 'Greenhouse at CEI'},

For each case-study section, optional properties:

    images: [{src: 'images/diagram.png', alt: 'Describe diagram', caption: 'Figure 1'}],
    documents: [{label: 'Read report (PDF)', href: 'documents/report.pdf'}],

For an experience/education/recognition entry, optional property:

    logo: 'images/logo.svg',

Only use images and logos you have permission to publish. Portrait is optional in content.js. No images or documents are bundled yet.

## New projects
Copy an existing project object in content.js, choose a unique id (e.g. project-three), and adjust title, category, date, summary and sections. New projects automatically use project.html?id=project-three. No new HTML page required. Existing CEI and football URLs stay unchanged.

## Before sharing with employers
Verify qualifications, dates, academic recognition, project permissions and public contact details. Never upload confidential material. The font is Inter if installed, otherwise Arial/Helvetica. Website is static JavaScript, not a visual CMS.

## Version 1.2 revised
Home, About and Contact content updated; project case study sections and research content retained from v1.1. Edit content.js for routine changes. The phone is in international format; the renderer strips spaces for dialling. To publish, upload content.js, site.js and style.css to the repository root and commit. Review publicly visible personal information first.
