# CSPB Student & Alumni Portfolio prototype

This is a static website prototype populated with 16 profiles condensed from the supplied resumes. No original resumes or private contact details are included. Dates, qualifications and employers are reported as of the source resumes, not independently verified. An anticipated graduation date remains anticipated pending confirmation. Names and accomplishments are real, and portrait files are not provided; the interface uses initials rather than made-up portraits.

## Preview locally

From this folder, run:

    python -m http.server 8000

Open http://localhost:8000. Alternatively, open the separately supplied single-file HTML preview without starting a server.

## GitHub Pages

When the profiles are approved for publication, create a project repository (e.g. `cspb-portfolio`), copy this folder's contents into its root, and enable Pages from the default branch and root. This draft includes a noindex directive, which is not access control. Do not commit the raw resumes, private contact information, permission records, or unapproved applicant data. A static public site may be accessed by anyone even if not indexed.

## Maintenance

`alumni.json` contains each structured profile. Add or edit records, preserving unique kebab-case IDs. The website creates the directory and individual hash-based URLs dynamically. Use a relative path (e.g. `images/name.jpg`) for an approved portrait or retain null. The page provides client-side search, two filters, profile navigation and browser print/save PDF.

For this prototype, the fields are name, id, focus, background (category), prior_discipline, graduation (reported date or null), summary, skills, interests, education, experience, projects, links and photo. Use an empty list or null for unknown information. Keep participant approval and source resumes outside the public repository. Have CE review branding, publication approval and accessibility before launch.

When adding profiles, use only the participant's approved professional information. Avoid personal contacts, private details, GPA, and unverified claims; keep any current status or employment date clearly qualified.
