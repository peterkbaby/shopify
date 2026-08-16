# AI Workflow Notes

- Used AI to inspect the assignment page, extract the embedded `purelane-homepage.html`, and identify the five required prototype sections.
- Delegated mechanical extraction of CSS/JS from the prototype to avoid hand-copy drift.
- Kept the Shopify conversion hand-authored: Liquid schema, section settings, product-data wiring, and accessibility states were reviewed directly.
- Main failure mode: the prototype is a single global document, so blindly pasting it into Dawn would create brittle global CSS and duplicate IDs. I split it into sections and guarded shared assets instead.
- To systematise this for repeated builds, I would add a checklist that maps every static prototype card to one of: native Shopify product field, section setting, block setting, or product metafield.
