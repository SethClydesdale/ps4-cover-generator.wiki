[<< Home](https://github.com/SethClydesdale/ps4-cover-generator/wiki)

## Getting Started
To contribute images you'll have to fork the repository or clone the repo to your computer. Once you do that, you can access the [images folder](https://github.com/SethClydesdale/ps4-cover-generator/tree/master/resources/images) under resources. To add a new section simply create a new folder with a name in [kebab-case](https://en.wikipedia.org/wiki/Letter_case#Special_case_styles). (see examples below)

- God of War --> god-of-war
- Ratchet and Clank --> ratchet-and-clank
- Little Big Planet --> little-big-planet

Once the folder is created you can drop your images inside; however, we suggest you follow the rules laid out below to ensure the images are optimized.

### General Tips
- transparent images should be the PNG file type, EXCEPT thumbnails.
- backgrounds and images used as thumbnails should be the JPG file type.
- always include a logo image, logo images should be PNG with a max width of 200 pixels wide.
- file names for the images should be relevant to the content. (e.g. drake, uncharted, etc..)
- images should be prepended w/two-digit numbers starting with 0 (e.g. drake-00.png, drake-01.png, etc..)
- thumbnail names should have the same name, but contain the suffix "_tn" to indicate the image is a thumbnail.
- categories in images-list.js should be ordered alphabetically.

### Max Image Height and Width
The image dimensions should be at or below the following values.

- Max Width: 1920 pixels wide
- Max Height: 1280 pixels tall

If an image is bigger than one of these values, we suggest you edit it to reduce the size of the image so it's within the specified limits.

### Thumbnails
So PS4 Cover Generator runs smoothly on the PS4, we make use of small thumbnails which are light in size. Once all of your images are the proper size we suggest using [codepo8](https://github.com/codepo8)'s thumbnail generator.

- Link: http://www.makethumbnails.com/

Once you're on the page, please set the options to the following:

- Dimensions: 300x200
- Fixed: No (Uncheck the checkbox)
- Background Color: r:0, g:119, b:204; hue:137, sat:240, lum:96
- Quality: 80

Once the options are set, just drag and drop your images in and it'll create the thumbnails.

### Compressing Images
Once you have your images and thumbnails done, your next task will be to compress your images. Go to https://tinypng.com/ and compress all of the images you have created. After this step you'll be done and ready to move all of your images to your new folder in the images folder.

## Sending the Images Online
Once you have all the images in your new folder, you'll need to edit the [images-list.js](https://github.com/SethClydesdale/ps4-cover-generator/blob/master/resources/images-list.js) file with links to the images. The syntax used for defining new categories and images is as follows...

```javascript
'image' : { // name of the category -- should be the same as your image folder
  thumb : 'image-logo.png', // logo image for the category
  images : [
    // images in this category
    'image-00.png',
    'image-01.png',
    'image-02.png'
  ]
}
```

All you need to do is add your new images to the list by including their file name only. Thumbnail images should NOT be added to this list.

If you're using Chrome, you can make the job easier by copying the location of your folder and going to it in Chrome. Once viewing the folder contents in Chrome, execute the following script to automatically generate an array for **images**.

```javascript
// This script is for use in the browser while viewing a local folder
// Execute it in the console to generate an image array
for (var a = document.querySelectorAll('.file'), i = 0, j = a.length, str = ''; i < j; i++) {
  if (!/_tn/.test(a[i].href)) { // excludes thumbnails
    str += "'" + a[i].innerHTML + "'" + (i == j - 1 ? '' : ',\n');
  }
}

copy(str); // copies the array to your clipboard
str; // shows the result so you can review it
```

Then all you need to do is paste the output inside the **images** array, add it to images-list.js, and minify it.

## Testing your Build
Once you've done all the above, we suggest testing PS4 Cover Generator by opening the **index.html** file in the root of the project folder. Go add a new image and if you see the new category you added, then the changes you made were successful! If you don't see your new category you may need to review the changes you made or contact us for support. (you can do that by opening a new issue in this repo)

With success, you can open a new merge request and we'll review your changes.