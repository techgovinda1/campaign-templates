# Campaign Templates

A collection of reusable HTML email campaign templates. Each campaign lives in its own folder and can be opened directly in a browser or imported into an email service provider (e.g. Mailchimp — templates use `*|MERGE|*` tag syntax where applicable).

## 📁 Repository structure

```
.
├── meeting/              # Meeting invite / follow-up email template
├── new-year-campaign/    # New Year greeting email template
├── thanks-giving/        # Year-end thank-you card email template
└── .gitignore
```

## Campaigns

### 1. `meeting/`
Email template for meeting invites or follow-ups.
> _TODO: add a short description of this template's purpose and audience._

### 2. `new-year-campaign/`
New Year greeting / promotional email template.
> _TODO: add a short description of this template's purpose and audience._

### 3. `thanks-giving/`
A year-end thank-you greeting card, styled as a photo postcard.

**Features:**
- Textured stone-paper background with a cream polaroid-style card
- Editable photo — click the image to swap in a new one
- Inline-editable copy (salutation, body paragraphs, sign-off, names) — click any text to edit directly in the browser
- Hand-drawn monogram stamp accent
- Email footer with unsubscribe / preferences links and `*|EMAIL|*` / `*|LIST:ADDRESSLINE|*` merge tags for ESP compatibility
- Mobile-responsive layout

**File:** `thanks-giving/index.html`

## Usage

1. Clone the repo:
   ```bash
   git clone <your-repo-url>
   ```
2. Open any campaign's HTML file directly in a browser to preview.
3. Edit the inline-editable text/images in-browser, or edit the HTML/CSS source directly.
4. For email sending, upload the HTML to your ESP (Mailchimp, etc.) and map the merge tags to your recipient fields.

## Adding a new campaign

1. Create a new folder at the repo root named after the campaign (e.g. `campaign-name/`).
2. Add a self-contained `index.html` (inline CSS/JS, no external dependencies other than Google Fonts).
3. Add a section for it in this README following the format above.

## License

> _TODO: add a license if this repo will be shared outside your team._
