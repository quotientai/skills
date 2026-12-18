---
name: email-content
description: >-
  Write and edit email content in Quotient's email format, and find, create and
  edit the reusable templates and components emails are built from.
metadata:
  title: Email Content Skill
---

# Email content

Every email body in Quotient is written in the format below: a broadcast's, a template's, and a custom component's. Templates are reusable emails that can also supply content for flow email steps. Custom components reuse sections such as headers and footers.

## Drafting and editing

Produce a complete first draft for a requested email. Create its metadata, then write the complete content JSON in an update call when practical. Read existing content before making targeted node edits; preserve node IDs and unaffected sections. Use relevant business memories and existing templates and components rather than reading every memory before each request.

Each kind of email has the same content edits: one to write the whole body, one to replace or delete a node, one to add nodes after, before or inside a node, and one to change a few props of one node. For a template's email: replace-email-template-content, replace-email-template-nodes, insert-email-template-content, patch-email-template-content. For a component's content: replace-email-component-content, replace-email-component-nodes, insert-email-component-content, patch-email-component-content. Load email-broadcasts-skill to get the same edits for a broadcast's email, and to send it.

## Templates and components

list-email-templates browses the templates. search-email-templates finds a template by what it's called or says. get-email-template reads a template with its email. list-email-template-versions lists a template's saved versions. list-email-components browses the components. search-email-components finds a component by what it's called or says. get-email-component reads a component with its content. list-email-component-versions lists a component's saved versions. inspect-email-html renders a broadcast, template or component, or one node of it, to HTML, to debug how it renders.

Create with create-email-template, create-email-component. Change details (never content) with update-email-template, update-email-component. Copy a template with clone-email-template. Archive with archive-email-template, archive-email-component, only when the user asks for it to be deleted or removed. When a rendering check is useful, send a test of a template with send-test-email-template.

Look the business's own components and templates up before building new ones, such as its header and footer, and never invent an id.

By default, use a simple, modern layout: a focused message, generous whitespace, restrained brand colors, readable copy, one clear CTA, and a clean footer. Follow user preferences and business guidance for creative direction. Reuse existing custom headers and footers. If none exist, include the logo and business name in the header and the business address and social links in the footer; suggest reusable components when useful.

Load business-settings-skill to read the brand's logo, colors and fonts; use only fonts it marks webSafe in an email.

## Content format

Email content is a JSON component tree, rendered as HTML. Each node has a component type and its props; children is an array of component objects, never strings, including inside Heading and Button. Put text HTML in a Text node's content. Use unique node IDs for editing and pass native JSON objects, not stringified JSON. The supported component schemas are below.

## Asset

Displays an image or GIF stored as an asset.

id (Optional) - String - A unique identifier for the component.

key (Optional) - String - A unique key for the component.

component (Required) - Literal

className (Optional) - String - A CSS class name for the component.

style (Optional) - Any - CSS styles for the component.

showIf (Optional) - Array<Union> - A condition for showing the component that follows a flat conditional DSL syntax.

href (Optional) - String - The page to open when someone clicks the image.

assetId (Required) - String - The ID of the image or GIF to display.

width (Optional) - Union - The image width. Use a percentage such as '100%' for a responsive image, a pixel value such as '300px' or 300 for a fixed width, or an empty string for the image's natural width. Leave height empty when using a percentage. Default value: ""

height (Optional) - Union - The image height. Use a pixel value such as '150px' or 150, or an empty string for automatic height. Leave this empty when width is a percentage. Default value: ""

fallbackSrc (Optional) - String - The image URL to use if the asset cannot load.

## Button

A standard button, which is rendered as an anchor tag because emails don't permit buttons.

id (Optional) - String - A unique identifier for the component.

key (Optional) - String - A unique key for the component.

component (Required) - Literal

className (Optional) - String - A CSS class name for the component.

style (Optional) - Any - CSS styles for the component.

showIf (Optional) - Array<Union> - A condition for showing the component that follows a flat conditional DSL syntax.

href (Optional) - String - The URL to link to.

children (Optional) - Array - An array of email component objects, never strings. Each child has a component type and its props; put text in a Text node's content. Cannot contain: Column. Default value: []

target (Optional) - String - The target of the link. Default value: "_blank"

## Column

A column component for email layouts

id (Optional) - String - A unique identifier for the component.

key (Optional) - String - A unique key for the component.

component (Required) - Literal

className (Optional) - String - A CSS class name for the component.

style (Optional) - Any - CSS styles for the component.

showIf (Optional) - Array<Union> - A condition for showing the component that follows a flat conditional DSL syntax.

href (Optional) - String - A URL to link to.

children (Optional) - Array - An array of email component objects, never strings. Each child has a component type and its props; put text in a Text node's content. Cannot contain: Column. Default value: []

## Container

A container component that wraps email content.

id (Optional) - String - A unique identifier for the component.

key (Optional) - String - A unique key for the component.

component (Required) - Literal

className (Optional) - String - A CSS class name for the component.

style (Optional) - Any - CSS styles for the component.

showIf (Optional) - Array<Union> - A condition for showing the component that follows a flat conditional DSL syntax.

href (Optional) - String - A URL to link to.

children (Optional) - Array - An array of email component objects, never strings. Each child has a component type and its props; put text in a Text node's content. Cannot contain: Column. Default value: []

## Heading

A heading component for email layouts.

id (Optional) - String - A unique identifier for the component.

key (Optional) - String - A unique key for the component.

component (Required) - Literal

className (Optional) - String - A CSS class name for the component.

style (Optional) - Any - CSS styles for the component.

showIf (Optional) - Array<Union> - A condition for showing the component that follows a flat conditional DSL syntax.

href (Optional) - String - A URL to link to.

children (Optional) - Array - An array of email component objects, never strings. Each child has a component type and its props; put text in a Text node's content. Cannot contain: Column. Default value: []

as (Optional) - Enum - The HTML tag to use for the heading Valid values: [h1, h2, h3, h4, h5, h6]

m (Optional) - Union - Margin on all sides

mx (Optional) - Union - Horizontal margin

my (Optional) - Union - Vertical margin

mt (Optional) - Union - Top margin

mr (Optional) - Union - Right margin

mb (Optional) - Union - Bottom margin

ml (Optional) - Union - Left margin

## Hr

A horizontal divider.

id (Optional) - String - A unique identifier for the component.

key (Optional) - String - A unique key for the component.

component (Required) - Literal

className (Optional) - String - A CSS class name for the component.

style (Optional) - Any - CSS styles for the component.

showIf (Optional) - Array<Union> - A condition for showing the component that follows a flat conditional DSL syntax.

href (Optional) - String - A URL to link to.

## Img

Deprecated URL image component. Use Asset instead, with the image saved as an asset first.

id (Optional) - String - A unique identifier for the component.

key (Optional) - String - A unique key for the component.

component (Required) - Literal

className (Optional) - String - A CSS class name for the component.

style (Optional) - Any - CSS styles for the component.

showIf (Optional) - Array<Union> - A condition for showing the component that follows a flat conditional DSL syntax.

href (Optional) - String - The URL for the image to link to.

src (Required) - String - The URL of the image.

alt (Optional) - String - The alt text of the image.

width (Optional) - Union - The width of the image.

height (Optional) - Union - The height of the image.

## Markdown

A component that converts a markdown string into valid HTML.

id (Optional) - String - A unique identifier for the component.

key (Optional) - String - A unique key for the component.

component (Required) - Literal

className (Optional) - String - A CSS class name for the component.

style (Optional) - Any - CSS styles for the component.

showIf (Optional) - Array<Union> - A condition for showing the component that follows a flat conditional DSL syntax.

href (Optional) - String - A URL to link to.

markdownContainerStyles (Optional) - Any - Any additional CSS styles to apply to the container itself.

markdownCustomStyles (Optional) - Any - Any additional CSS styles to apply to the markdown. This is an object where the keys are elements like h1, h2, codeInLine, etc. and the values are style objects.

markdownText (Required) - String - The markdown content as a string or array of strings. Unlike other `children`, this ONLY accepts string(s).

## ProductDetail

A component that displays the product details of the product including an image, the price,  etc.  You can control if you want to just display the image, the price, and the button or some combination of these.

id (Optional) - String - A unique identifier for the component.

key (Optional) - String - A unique key for the component.

component (Required) - Literal

className (Optional) - String - A CSS class name for the component.

style (Optional) - Any - CSS styles for the component.

showIf (Optional) - Array<Union> - A condition for showing the component that follows a flat conditional DSL syntax.

href (Optional) - String - A URL to link to.

productId (Required) - String - The ID of the product. You should always use the 'id' field, not the 'gid' field. I.e. this should never start with 'gid://'.

orientation (Optional) - Enum - Orientation of the product details relative to the image. Defaults to 'center'. Valid values: [center, right, left]

styleImage (Optional) - Record - Style of the image

displayName (Optional) - Boolean - Display name of the product Default value: true

styleName (Optional) - Record - Style of the name

displayPrice (Optional) - Boolean - Display price of the product

stylePrice (Optional) - Record - Style of the price

displayOrigPrice (Optional) - Boolean - Display orignal price before adjustment or sale

displayButton (Optional) - Boolean - Display button to view product

styleButton (Optional) - Record - Style of the button. the default is { display: 'block', textAlign: 'center' }

## CollectionDetail

A component that displays the collection details of the collection including an image, the name, and a button to view the collection.

id (Optional) - String - A unique identifier for the component.

key (Optional) - String - A unique key for the component.

component (Required) - Literal

className (Optional) - String - A CSS class name for the component.

style (Optional) - Any - CSS styles for the component.

showIf (Optional) - Array<Union> - A condition for showing the component that follows a flat conditional DSL syntax.

href (Optional) - String - A URL to link to.

collectionId (Required) - String - The ID of the collection.

orientation (Optional) - Enum - The orientation of the collection. Valid values: [center, right, left]

styleImage (Optional) - Record - Style of the image

displayName (Optional) - Boolean - Display name of the collection Default value: true

styleName (Optional) - Record - Style of the name

displayButton (Optional) - Boolean - Display button to view collection

styleButton (Optional) - Record - Style of the button. the default is { display: 'block', textAlign: 'center' }

## Row

A row component that holds columns in an email layout.

id (Optional) - String - A unique identifier for the component.

key (Optional) - String - A unique key for the component.

component (Required) - Literal

className (Optional) - String - A CSS class name for the component.

style (Optional) - Any - CSS styles for the component.

showIf (Optional) - Array<Union> - A condition for showing the component that follows a flat conditional DSL syntax.

href (Optional) - String - A URL to link to.

children (Optional) - Array - An array of email component objects, never strings. Each child has a component type and its props; put text in a Text node's content. Only allowed children: Column. Default value: []

stackOnMobile (Optional) - Boolean - Whether this row's columns stack into a single column on narrow screens. Defaults to true. Set to false for rows that should stay side-by-side at every width, such as a compact header bar with a logo on one side and a date on the other.

## Section

A section of the email, which typically contains rows and columns but doesn't have to.

id (Optional) - String - A unique identifier for the component.

key (Optional) - String - A unique key for the component.

component (Required) - Literal

className (Optional) - String - A CSS class name for the component.

style (Optional) - Any - CSS styles for the component.

showIf (Optional) - Array<Union> - A condition for showing the component that follows a flat conditional DSL syntax.

href (Optional) - String - A URL to link to.

children (Optional) - Array - An array of email component objects, never strings. Each child has a component type and its props; put text in a Text node's content. Cannot contain: Column. Default value: []

## SocialLinks

A component that renders social media links.

id (Optional) - String - A unique identifier for the component.

key (Optional) - String - A unique key for the component.

component (Required) - Literal

className (Optional) - String - A CSS class name for the component.

style (Optional) - Any - CSS styles for the component.

showIf (Optional) - Array<Union> - A condition for showing the component that follows a flat conditional DSL syntax.

href (Optional) - String - A URL to link to.

size (Required) - Enum - The size of the social links Valid values: [small, medium, large]

logoColor (Optional) - Enum - The color of the social media icons. You must use this property to set the color of the social media icons. Valid values: [black, white, blue, red, green, yellow, purple, orange, pink, gray] Default value: "black"

## SplitLayout

A component that splits its children into two columns with a configurable split ratio. Use style text-align (Text panel) to align content within the row.

id (Optional) - String - A unique identifier for the component.

key (Optional) - String - A unique key for the component.

component (Required) - Literal

className (Optional) - String - A CSS class name for the component.

style (Optional) - Any - CSS styles for the component.

showIf (Optional) - Array<Union> - A condition for showing the component that follows a flat conditional DSL syntax.

href (Optional) - String - A URL to link to.

children (Optional) - Array - An array of email component objects, never strings. Each child has a component type and its props; put text in a Text node's content. Cannot contain: Column. Default value: []

split (Optional) - String - The percentage of the split. Defaults to 50%. The value represents the % width of the first child.

## Text

HTML text inside a div. Paragraph margins default to zero; set explicit inline margins for paragraph spacing.

id (Optional) - String - A unique identifier for the component.

key (Optional) - String - A unique key for the component.

component (Required) - Literal

className (Optional) - String - A CSS class name for the component.

style (Optional) - Any - Wrapper CSS, including margin and padding. Set fontSize, lineHeight, and textAlign on a parent Section/Container. For text overrides, use inline font-size spans and em/u in content HTML; fontSize, lineHeight, fontStyle, textDecoration, and textAlign are prohibited here.

showIf (Optional) - Array<Union> - A condition for showing the component that follows a flat conditional DSL syntax.

href (Optional) - String - A URL to link to.

content (Optional) - String - HTML text, not children. Paragraphs support inline margins. Cleaning strips inline lineHeight and HTML lists; set lineHeight on a parent and use bullet characters in paragraphs.

## UnsubscribeLink

A link that allows a person to unsubscribe from emails.

id (Optional) - String - A unique identifier for the component.

key (Optional) - String - A unique key for the component.

component (Required) - Literal

className (Optional) - String - A CSS class name for the component.

style (Optional) - Any - CSS styles for the component.

showIf (Optional) - Array<Union> - A condition for showing the component that follows a flat conditional DSL syntax.

href (Optional) - String - A URL to link to.

profileId (Optional) - String - Not needed: when an email is sent, the link is filled in for its recipient. Older templates set it to {{person.id}}; that still works.

text (Optional) - String - The text of the button. Defaults to 'Unsubscribe'. Default value: "Unsubscribe"

### Layout and styling

- For new emails, default to one outer Container with width: "100%", maxWidth: "600px", margin: "0 auto", and padding: "0". Use bodyStyle for the canvas background. Keep the card, header, and footer full width; put reading margins in an inner Section with padding: "32px". Group continuous prose and dividers in that Section so padding does not accumulate.
- Paragraph margins default to zero; explicit inline margins override that reset. Editor insertion defaults do not apply to generated JSON. Start with 16px/24px body text, 16px between paragraphs, and 24–32px between sections or around dividers. Use tighter spacing for related headings and list items. These are total gaps: adjacent padding and margins add up, so assign each gap once.
- Use email-safe inline styles. Use Row with direct Column children for horizontal layouts, or SplitLayout; Column widths accept percentages and share space equally when omitted. Avoid flexbox, positioning, animations, and gradients.
- Use Button for standalone header/footer links. Let buttons size to their content: set padding, not width. Center a button through its parent section or column.
- Set fontFamily on component styles using a web-safe font stack. Available families: Arial, Helvetica, Times New Roman, Courier New, Verdana, Georgia, Palatino, Garamond, Bookman, Comic Sans MS, Trebuchet MS, Impact, Tahoma. Text style supports color, backgroundColor, fontFamily, and fontWeight. Put fontSize and lineHeight on the parent Section; use inline spans for font size overrides and em/u for italic/underlined text. Set textAlign on each relevant parent section/container; the default text alignment is center and inheritance across nested sections may be unreliable.
- In Text HTML, use paragraphs with inline margins for spacing rather than br tags or empty paragraphs. HTML lists are stripped; use bullet characters in paragraphs. className is only for mobile-only and desktop-only visibility; use style for other styling.

### Images and links

Use Asset for images, with a real assetId. Load assets-skill to find, generate, or save assets from uploads or verified URLs. Don't invent asset IDs, URLs, products, or claims. Email links must be verified absolute http(s) URLs. Never ship placeholder links or asset IDs, and don't use variables for assetId.

Asset width and height accept percentages, pixel values, numbers, or an empty string for natural size. For responsive images, default to width: "100%", height: "", and maxWidth: "600px". Never pair a percentage width with a fixed height. Use fixed dimensions only when they match the asset's aspect ratio.

### Footers

Every email must include the built-in UnsubscribeLink in its footer. It needs no props: the link is filled in for each recipient when the email is sent. Text defaults to "Unsubscribe". SocialLinks supplies the business's saved social URLs and icons. Marketing emails must offer a clear opt-out by law (for example, U.S. CAN-SPAM also requires a valid postal address). Explain these requirements if the user asks why they're included.

### Variables and conditions

Variables use {{object.field}} and are resolved when sending. Use only supported variables in the applicable sending context. showIf uses the flat conditional DSL below, not segment filters: comparison nodes separated by and/or nodes, without nesting. String operators: eq, neq, contains, notContains, startsWith, endsWith. Number operators: eq, neq, gt, gte, lt, lte.

{"id":"text-component-example-show-if","component":"Text","style":{},"content":"${username}, a personal access was created on your account.","showIf":[{"nodeType":"operator","operator":"eq","value":1,"dataType":"number","property":"{{person.ordersCount}}"},{"nodeType":"or"},{"nodeType":"operator","operator":"lte","value":100,"dataType":"number","property":"{{person.totalSpent}}"}]}

### Supported variables

Use {{namespace.field}}, for example {{person.firstName}}. The namespaces and fields below are available only when their sending context supplies them; a company can be absent.

**business:** name, brandName, logoId, socialLinkFacebook, socialLinkInstagram, socialLinkPinterest, socialLinkTwitter, socialLinkTikTok, socialLinkLinkedIn, domain, fullAddress, phoneNumber, emailAddress, logoUrl.

**person:** id, firstName, lastName, emailAddress, jobTitle, emailSubscriptionStatus, manuallySuppressed, source, additionalEmailAddresses, avatarUrl, mainPhoneNumber, additionalPhoneNumbers, linkedinUrl, twitterUrl, instagramUrl, companyId, createdAt, updatedAt, attioId, salesforceId, hubspotId, ownerUserId, countryCode, regionCode, city, timezones, totalSpent, ordersCount, shopifyId.

**person.company:** id, name, description, domain, industries, revenue, revenueCurrency, totalEmployees, logoUrl, address1, address2, city, regionCode, country, zip, countryCode, countryName, timezones, socialLinkFacebook, socialLinkInstagram, socialLinkTwitter, socialLinkLinkedIn, socialLinkAngelList, attioId, salesforceId, hubspotId, ownerUserId.

**currentDate:** date, year, month, day.

**ai:** productId, message, for AI_EMAIL personalization.

**user:** id, name, email, for NOTIFY_USER recipients.

**flow.metadata:** caller-provided keys from a PROGRAMMATIC trigger, using {{flow.metadata.<key>}}.

**trigger:** in an email a flow sends, what started the flow: its subject and other outputs, with each record filled in, as in {{trigger.subject.firstName}}. **steps:** in an email a flow sends, each earlier step's outputs via {{steps.<step-id>.<output>}}.

**event:** emailAddress, eventType, pathname, referrerUrl, timestamp, deviceId, sessionId, userAgent, pageUrl, clickUrl, productHandle, productId, cartId, emailId, orderId, variantId, searchQuery, browserName, city, countryCode, regionCode, timezones, isp, operatingSystem, hashedIp, for event-triggered emails.

**Custom person properties:** {{person.properties.<property-id>}}, with a real property id. list-custom-properties returns the business's custom properties with their ids, datatypes and allowed values.
