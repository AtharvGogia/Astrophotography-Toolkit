# Atharv footer

A reusable footer with Atharv Gogia’s signature, profile links, a project repository link, and credit notes. It uses HTML and CSS.

1. Copy the folder’s files into your project. Keep the paths from `footer.css` to the `fonts/` and `logo/` folders.
2. Link the stylesheet in the page’s `<head>` with `<link rel="stylesheet" href="path/to/footer.css">`. Adjust the path to match your project.
3. Paste the contents of `footer.html` where the footer should appear.
4. Follow the HTML comments to update the repository URL, sign-off, and credit notes. The GitHub and LinkedIn links are fixed.

Open `demo.html` to see light and dark examples.

## Theme settings

Override these custom properties on the footer element or in a rule loaded after `footer.css`.

| Custom property | Default | Controls |
| --- | --- | --- |
| `--ag-footer-background` | `#f7f7f5` | Footer background |
| `--ag-footer-ink` | `#062a37` | Signature, logo, and main divider |
| `--ag-footer-muted` | `#4b555b` | Credit notes |
| `--ag-footer-hairline` | `rgb(20 30 35 / .14)` | Link row dividers |
| `--ag-footer-link-color` | `var(--ag-footer-ink)` | Navigation links and highlighted credit links |
| `--ag-footer-focus-color` | `#6d3fe0` | Keyboard focus outline |
| `--ag-footer-display-font` | `"Mona Sans", "Segoe UI Variable Display", "Segoe UI", sans-serif` | Name |
| `--ag-footer-body-font` | `"Segoe UI Variable Text", "Segoe UI", system-ui, -apple-system, sans-serif` | Labels, links, and notes |
| `--ag-footer-max-width` | `1240px` | Maximum width of the content area with the default side padding |
| `--ag-footer-padding-inline` | `max(22px, min(7vw, 100px), calc((100% - var(--ag-footer-max-width)) / 2))` | Side padding |
| `--ag-footer-padding-top` | `clamp(36px, 6vw, 80px)` | Top padding |
| `--ag-footer-padding-bottom` | `clamp(24px, 4vw, 48px)` | Bottom padding |

Mona Sans is distributed under the [SIL Open Font License](fonts/OFL.txt).
