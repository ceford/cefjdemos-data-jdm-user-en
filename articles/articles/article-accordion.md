<!--
{
  "source": "https://guide.joomla.org/how-to-guides/native-accordions",
  "title": "Article: Edit - Accordion",
  "description": "", 
  "author": ""
}
-->

> An accordion is a vertically stacked set of interactive headings that each contain a title and a content snippet. The headings function as controls that enable users to reveal or hide their associated sections of content. Accordions are commonly used to reduce the need to scroll when presenting multiple sections of content on a single page.

Use cases include:

- FAQs and help documentation
- Long articles with optional deep-dive sections
- Code examples or configuration instructions
- Mobile-friendly content layouts

## Example

Here is an example from a Holiday home description:

<div class="p-2 border border-1">
<details>
    <summary>Property Description</summary>
    <p>On an isolated island with wonderful views...</p>
</details>

<details>
    <summary>Location Map</summary>
    <p>![Treasure Island](../../../en/images/articles/article-accordion/01-location-map.png)</p>
</details>
</div>

A sequence of accordions may be individually open or closed. Exclusive accordions with a shared name attribute close an open accordion when another accordion is selected.

### Powered by Native HTML

The accordion feature relies on standard HTML disclosure elements:

- `<details>` defines a collapsible container
- `<summary>` provides the visible toggle

These elements are part of the HTML specification and are supported by all modern browsers. It works anywhere Joomla renders HTML — articles, modules and custom fields.

Prior to 2024 accordions were often implemented with JavaScript and hand-crafted accessibility attributes that were difficult to compose and often omitted.

### Accessible by default

With `<details>` and `<summary>`:

- The open and closed state is automatically exposed.
- Focus behaviour is correct by default.
- Screen readers announce the control properly.

## How to insert an accordion with TinyMCE

An accordion icon has been available in TinyMCE since Joomla 5.2. If it is not present in your toolset you need to edit the TinyMCE plugin. Select a toolset and drag the Accordion icon from the list of available tools to a suitable location in the tools for the selected set. The following screenshot shows the available Accordion icon outlined in red and the inserted icon outlined in green.

![Screenshot of the TimyMCE plugin edit form](../../../en/images/articles/article-accordion/02-edit-tinymce-plugin.png)

Save the edit form and then go to an article, custom module or any other component that uses TinyMCE for data entry.

## Workflow

1. Open an article or custom HTML field using TinyMCE.
2. Enter a heading or line of text.
3. Select the line of text and then the Accordion button.
4. Add content beneath the heading.
5. Save and Preview the result.

Select the *Toggle Editor* button to see the HTML source:

```html
<details class="mce-accordion" open="open">
<summary>Accordion Item 1</summary>
<p>Accordion body… The quick brown fox jumps over the lazy dog!</p>
</details>
```

The default behaviour is to show the accordion *open* to show the accordion body content. To show the accordion closed remove the `open="open"` attribute from the details tag. There is a tool to toggle this attribute. It appears when an accordion is selected:

![Edit an accordion in an article](../../../en/images/articles/article-accordion/03-edit-accordion.png)

### Exclusive accordions

Single accordions can be placed anywhere in a body of text and be individually opened or closed. Sometimes it is desirable to have only one accordion open among a collection of related accordions, known collectively as exclusive accordions. This is achieved by adding a common `name` attribute to the details tag, as in this example:

```
<details class="mce-accordion" open="open" name="exclusive">
<summary>Accordion Item 1</summary>
<p>Some text for item 1.</p>
</details>
<details class="mce-accordion" name="exclusive">
<summary>Accordion Item 2</summary>
<p>Some text for item 2.</p>
</details>
```
The name can be anything suitable, so you can have several different exclusive accordions in a single document. Here is an example:

<div class="p-2 border border-1 mb-3">
<details class="mce-accordion" open="open" name="exclusive">
<summary>Accordion Item 1</summary>
<p>Some text for item 1.</p>
</details>
<details class="mce-accordion" name="exclusive">
<summary>Accordion Item 2</summary>
<p>Some text for item 2.</p>
</details>
</div>

## Styling Accordions with Bootstrap Classes

Bootstrap provides a number of utility classes, such as `color`, `padding`, `border` and `backgound` that you can enter directly into html. Example:

```html
<div class="p-2 border border-1">
<details class="mce-accordion" open="open" name="example">
<summary class="p-3 bg-primary-subtle border border-primary">Accordion Item 1</summary>
<p class="p-3 border border-1 bg-light">Some text for item 1.</p>
</details>
<details class="mce-accordion" name="example">
<summary class="p-3 bg-primary-subtle border border-primary">Accordion Item 2</summary>
<p class="p-3 border border-1 bg-light">Some text for item 2.</p>
</details>
</div>
```

Which renders like this:

<div class="p-2 border border-1 mb-3">
<details class="mce-accordion" open="open" name="example">
<summary class="p-3 bg-primary-subtle border border-primary">Accordion Item 1</summary>
<p class="p-3 border border-1 bg-light">Some text for item 1.</p>
</details>
<details class="mce-accordion" name="example">
<summary class="p-3 bg-primary-subtle border border-primary">Accordion Item 2</summary>
<p class="p-3 border border-1 bg-light">Some text for item 2.</p>
</details>
</div>

## Styling Accordions with CSS

Browsers apply minimal default styling to disclosure elements. CSS is where the real power lies and Joomla’s Bootstrap integration with Cassiopeia makes this especially elegant.

### Button-style Summary Headings

```css
summary {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: var(--primary);
  color: var(--white);
  padding: .75rem 1rem;
  border-radius: .375rem;
}

details[open] summary {
  border-bottom-left-radius: 0;
  border-bottom-right-radius: 0;
}
```

### Add a simple open/close indicator

```css
summary::after {
  content: "+";
  font-weight: bold;
}

details[open] summary::after {
  content: "–";
}
```

### Removing the Default Browser Marker

```css
summary::-webkit-details-marker {
  display: none;
}

summary {
  list-style: none;
}
```

### Joomla Overrides and Integration Strategy

1. Add CSS to your template’s custom stylesheet
2. Scope styles if needed (for example .article-content details)
3. Use Bootstrap CSS variables for long-term compatibility

If you do choose to create layout overrides, keep the `<details>` and `<summary>` structure intact. Replacing them with generic `<div>` markup means rebuilding accessibility from scratch.

## Sources

- [Accordion Pattern (Sections With Show/Hide Functionality)](https://www.w3.org/WAI/ARIA/apg/patterns/accordion/) from the [Aria Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/)
- [Native Accordions in Joomla: Accessible, Semantic, and Bootstrap-Friendly](https://magazine.joomla.org/issues/2026/february-2026/native-accordions-in-joomla-accessible-semantic-and-bootstrap-friendly) by [Brian Teeman](https://brian.teeman.net)
- [Bootstrap Quick Start](https://getbootstrap.com/docs/5.3/getting-started/introduction/)
