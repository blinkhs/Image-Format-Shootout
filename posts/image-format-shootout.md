---
title: "Image Format Shootout"
tags: [PNG, JPEG, WebP, AVIF, image compression]
---

## Introduction

Images are an important part of the modern internet. They appear on websites, social media, online stores, and many other digital platforms. However, images can take up significant storage space and affect how quickly websites load. Because of this, choosing the right image format is an important part of web development. My project, Image Format Shootout, will compare four common image formats: PNG, JPEG, WebP, and AVIF. I will use the same photograph and save it in each format to compare file size, image quality, and browser support.

This topic matters because image formats affect both website performance and the experience of internet users. Large image files can make websites load slowly, especially for people using mobile devices or slower internet connections. Smaller image files can improve loading speeds and reduce data usage. However, reducing file size can sometimes decrease image quality. This creates an important challenge for developers who want their websites to look good while remaining fast and efficient. Understanding different image formats can help developers make better decisions when building websites and managing digital content.

Each image format has different strengths and weaknesses. PNG uses lossless compression, which preserves image details but can create larger files. JPEG uses lossy compression and became popular because it provides relatively small photographic images and works across nearly all browsers. WebP and AVIF are newer formats designed to improve compression while maintaining good visual quality. Although these newer formats offer advantages, their adoption depends on browser compatibility and existing web technologies.

Another important part of my project is understanding why JPEG remained popular for approximately twenty years despite the development of newer formats. I want to investigate how browser support, established technology, and developer habits influenced its continued use.

The main question this blog will answer is: Which image format provides the best combination of file size, image quality, and browser support, and why did JPEG remain so widely used for so long? By comparing these formats using the same photograph and researching their history, I hope to understand how image technology has evolved and which formats are most useful for modern web development.

## Experiment Setup

For the experiment, I used one photograph of a lizard at a resolution of 1920 × 1536 pixels. The source image supplied for the project was already a WebP file, so I opened and decoded it before exporting it into the four formats. This means the comparison uses the same decoded image as its starting point, but it is not a test from an untouched camera-original file.

I used Python 3.13.5 and the Pillow 12.3.0 imaging library. I exported the image as PNG with optimization enabled, JPEG at quality 85, WebP at quality 80, and AVIF at quality 50. The quality numbers are encoder settings and are not directly equivalent across formats. I kept the pixel dimensions the same for every output and checked each resulting file's actual format and size.

The steps were:

1. Open the supplied WebP photograph and convert it to RGB.
2. Save the decoded image as PNG, JPEG, WebP, and AVIF.
3. Check that all four outputs are 1920 × 1536 pixels.
4. Record each file's size in bytes and compare the images visually at the same dimensions.
5. Research current browser support using the MDN image format guide.

## Results: File Size

| Format | Encoding setting | File size | Approx. size |
| --- | --- | ---: | ---: |
| PNG | Optimized, lossless | 1,721,598 bytes | 1,681.2 KiB |
| JPEG | Quality 85 | 242,089 bytes | 236.4 KiB |
| WebP | Quality 80 | 137,160 bytes | 133.9 KiB |
| AVIF | Quality 50 | 77,336 bytes | 75.5 KiB |

In this test, AVIF created the smallest file. It was about 95.5% smaller than the PNG output. WebP was about 92.0% smaller than PNG, and JPEG was about 85.9% smaller. AVIF was also about 43.6% smaller than WebP in this particular export.

The results show how much compression can affect image downloads. A smaller image generally takes less data to transfer, which can help a page load faster. However, these percentages describe this photograph and these encoder settings. They should not be treated as a guarantee that AVIF or WebP will always produce the same savings for every image.

## Image Quality Observations

I compared the four outputs visually at the same 1920 × 1536 dimensions. All four still showed the lizard clearly. PNG preserved the decoded source pixels exactly because PNG uses lossless compression. JPEG, WebP, and AVIF use lossy settings in this test, so they can discard some image information to reduce file size.

At normal viewing size, the three compressed versions remained recognizable and looked similar overall. Fine textures, such as the scales and edges around the lizard, are the areas where compression differences are most likely to appear. The smallest file is not automatically the best choice if its compression creates visible artifacts. This visual check was not a formal blind quality test, and I did not calculate a quality score such as SSIM or PSNR.

One limitation is that the starting photograph was already encoded as WebP. The experiment therefore compares new exports made from a decoded WebP source; it cannot measure how each format would perform when each one is encoded directly from an original, uncompressed photograph.

## Browser Support

| Format | Browser support and practical use |
| --- | --- |
| PNG | Supported by all major browsers, including older browsers. Useful for transparency and lossless graphics. |
| JPEG | Supported by essentially all browsers, including older browsers. A dependable choice for photographs and broad compatibility. |
| WebP | Supported by current major browsers. Offers lossy and lossless compression and transparency. |
| AVIF | Supported by current major browsers, including Chrome, Edge, Firefox, Opera, and Safari. Older browser versions may not support it, so a fallback can still be useful. |

According to MDN, AVIF support arrived later than JPEG and PNG support. Its listed minimum versions include Chrome 85, Edge 121, Firefox 93, Opera 71, and Safari 16.1. WebP also has broad support in current browsers, but it does not have the same depth of historical compatibility as JPEG and PNG. Developers can use the HTML `<picture>` element to offer AVIF or WebP first and provide a JPEG or PNG fallback when needed.

## Why Did JPEG Stay Popular for So Long?

JPEG stayed popular because it solved an important problem: it made photographic images much smaller while remaining compatible with almost every browser, operating system, editing program, and website. Once a format is built into browsers and everyday tools, replacing it takes time. Developers also have existing image collections and workflows that already use JPEG, so changing formats requires testing, conversion, and sometimes updates to websites and content systems.

Newer formats did not become universal as soon as they were created. WebP was introduced years after JPEG and took time to gain broad browser support. AVIF arrived even later. The 2021 Web Almanac reported that JPEG still made up 41.8% of mobile image requests in its dataset, while WebP made up 6.9% and AVIF only 0.04%. The 2024 Web Almanac later reported strong growth in AVIF adoption over the preceding two years. This shows that newer formats are gaining use, but adoption across the entire web happens gradually.

The main lesson is that a technically better format does not automatically replace an older one. Browser compatibility, established tools, existing files, and developer habits all influence how quickly technology changes.

## Conclusion

Based on my experiment, AVIF produced the smallest file, followed by WebP, JPEG, and PNG. PNG is still useful when lossless quality or transparency is important, while JPEG remains a reliable option when maximum compatibility is needed. WebP and AVIF are strong choices for reducing the size of web photographs, especially when a site provides a fallback for browsers that do not support them.

For a modern website, I would consider serving AVIF first, WebP as another option, and JPEG as a fallback. The best format depends on the image, the required quality, and the audience's browsers. This project helped me understand that image optimization is a balance between file size, appearance, and compatibility—not simply choosing the format with the smallest file.

## References

- MDN Web Docs. "Image File Type and Format Guide." https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Formats/Image_types
- Google Developers. "WebP." https://developers.google.com/speed/webp
- Alliance for Open Media. "AV1 Image File Format (AVIF)." https://aomedia.org/specifications/avif/
- Cloudinary. "Developer Getting Started Guide." https://cloudinary.com/documentation/cloudinary_developer_get_started
- HTTP Archive. "Media." *2021 Web Almanac*. https://almanac.httparchive.org/en/2021/media
- HTTP Archive. "Media." *2024 Web Almanac*. https://almanac.httparchive.org/en/2024/media
- Millman, Nicole. "Why JPEGs Still Rule the Web." *IEEE Spectrum*. https://spectrum.ieee.org/jpeg-image-format-history
