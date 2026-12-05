# Brand assets

| File | Use |
|:--|:--|
| `icon.svg`, `logo.svg` | Sources of the Home Assistant brand images for light themes |
| `dark_icon.svg`, `dark_logo.svg` | The same for dark themes |
| `social-preview.svg` | Source of the 1280×640 link preview |
| `social-preview.png` | Link preview of the GitHub repository |

## Export

```bash
scripts/build-brand
```

The script needs Google Chrome. It writes the brand images to `custom_components/youtrack/brand/`
and `social-preview.png` to this folder.

## Upload the link preview

GitHub does not read the PNG from the repository. After changing it, upload it by hand under
**Settings → General → Social preview**.
