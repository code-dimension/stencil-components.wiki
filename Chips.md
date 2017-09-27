Component useful to render some info like topics, classifications, go on.

selector: `stc-chip`

## How to use

Component can render a chip with an image and a close icon (closeable). The default chip configuration show just a text.t

```html
// Just text
<stc-chip text="just a text"></stc-chip>

// With image
<stc-chip image="http://image.com/some/image.jpg" text="image chip"></stc-chip>

// Closeable
<stc-chip text="closeable chip" closeable></stc-chip>

// Closeable and with image
<stc-chip image="http://image.com/some/image.jpg" text="complete chip" closeable></stc-chip>
```

## Props

| name | type | description | 
| ----- | ----- | ---------- |
| text | string | Text will be showed in the center of chip |
| image | string | Url image will be showed on the left side of chip  |
| closeable | boolean |  Whether the chip can be closed. Default value é `false`. |

## Events

| name | value | description | 
| ----- | ----- | ---------- |
| close | void | Event trigged when user close the chip. This event only will be trigged if closeable prop be `true` |
| image | string | Url image will be showed on the left side of chip  |
| closeable | boolean |  Whether the chip can be closed. Default value é `false`. |
