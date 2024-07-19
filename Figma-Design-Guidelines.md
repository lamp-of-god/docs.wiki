The keywords "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED",  "MAY", and "OPTIONAL"
in this document are to be interpreted as described in [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119)

### Avoid Duplication Policy

1. All styles which appear more than once MUST be added as a local style (including, but not limited to: fonts, colors, shadows, strokes, etc)
2. All values which appear more than once SHOULD be added as a variables (e.g., common margins, paddings, etc.)
3. All elements in design which appear more than once SHOULD be a components

### Naming and Formatting Policy:

1. All pages and frames MUST be named properly
2. All asset's groups (logos, photos, icons, pictures, images to be exported) MUST be named properly
    1. One MUST group complex object consisting of several parts to be easily exportable
    2. One SHOULD prefer "kebab-case" when give name to the asset group
3. All non-asset's groups SHOULD be named properly
4. All variables and styles MUST be named and grouped semantically if possible / applicable
    1. One SHOULD group several colors to shades palettes. One SHOULD consider two colors to have the same shade if they have common hue (in terms of HSL/HSB)
5. One SHOULD prefer auto-layout feature over manual aligning items if possible

### Changes Policy

1. Playground MUST be separated from what developer get. Each page to be developed MUST have only one and the latest version of experiments (even if it is in design process)
2. One MUST flag component / frame / page as `ready-to-develop` when it is finished
3. One SHOULD use Figma versioning for any change in `ready-to-develop` components right after it was changed
    1. One MUST flag off component from `ready-to-develop` state in case changes were made until committing to Figma version
4. One MUST use meaningful descriptions for Figma versions so changes could be tracked

### General rules

1. `ready-to-develop` frames / pages / components MUST NOT have unnecessary hidden layers and extra elements
2. There SHOULD BE no more than 12 font styles across the project

### Example

An example of design following abovementioned rules can be found [there](https://www.figma.com/design/obXSBe7f20efb9M1rztnIg/Responsive-Landing-Page-Design-%7C-Website-Home-Page-Design-%7C-Agency-Website-UI-Design-(Community)?node-id=0-1&t=4DbdIKzQHZ5BfpGF-0)