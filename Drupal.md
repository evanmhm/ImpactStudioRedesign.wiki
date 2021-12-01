## Drupal
Drupal is the service that OSU uses for editing websites. With it's built in styling, it makes it easy for anyone to make a website within the OSU style guidelines. Things begin to get a bit tricky, however, when introducing custom elements (such as custom buttons and graphics). This page is a guide to getting started with Drupal.

### Drupal Navigation
To log into drupal and gain access to the editing features, go to https://impactstudio.oregonstate.edu/login and enter your OSU credentials (after being given access). This will bring you to the Dashboard page, which shows the pages you have created, which is most likely empty for the first time. Clicking on the home button in the top left hand corner (black header) brings you back to the site's homepage where you will now have the editor features.

![](https://github.com/evanmhm/ImpactStudioRedesign/blob/master/docs/drupal_header.png)

* Clicking Content brings you to all the pages of the website
* Dashboard brings you to your pages
* Clicking the Edit tab on a page brings you to the page's editor

### Drupal's Editor
Drupal's Editor works with sections called Paragraphs, with different types for multiple columns, background images, dividers, menus, regular sections, and more. Most Paragraphs where custom content is being placed will be of the type "1 Column Plain" or "1 Column With Margins." New paragraphs can be added at the bottom of the page with the dropdown showing all of the types. 

![](https://github.com/evanmhm/ImpactStudioRedesign/blob/master/docs/paragraph_type.png)
![](https://github.com/evanmhm/ImpactStudioRedesign/blob/master/docs/paragraph_type1.png)

New paragraphs can then be reordered by dragging the handle on the left side up and down (kinda finnicky.) Opening up a paragraph shows you the options and content. For the regular "1 Column With Margins" paragraph, the rich text editor is shown first:

![](https://github.com/evanmhm/ImpactStudioRedesign/blob/master/docs/paragraph_richtext.png)

This view lets you edit text similar to Word and import images from Drupal, however, what it's actually doing is generating HTML and applying the necessary styling. To see this HTML and also to insert our own custom content/styling/javascript, use the "Switch to plain text editor" button (don't switch the text format from Full HTML, that changes how the content is displayed on the site). After clicking this you'll get the much more simple plain text box:

![](https://github.com/evanmhm/ImpactStudioRedesign/blob/master/docs/paragraph_plaintext.png)

This is where you can paste in code from the repository, which is edited in the text editor of your choice (I use GitHub's Atom editor because it's simple and has GitHub integration). My workflow usually goes as so:

* Make a change in my text editor
* Click the Edit tab
* Find the paragraph and switch to plain text mode
* Paste in new changes from text editor
* Save at bottom of page and review changes on live site

The problem with keeping the text files separately is that any changes you make in the Drupal editor could potentially be lost (by pasting an older version of the file in) if you don't back-copy the changes into the repository's files. For this reason, I have tried to only use files for custom content (content that can't be made only with the rich text editor) and only make changes for those paragraphs inside of Atom. 

### Media on Drupal

Images in Drupal are stored in the Drupal photo library and can be imported by using the media button (all the way on the right) in the Rich Text Editor.

![](https://github.com/evanmhm/ImpactStudioRedesign/blob/master/docs/add_media1.png)

This button opens the Drupal photo import menu in which you can upload a new image (make sure it's served publicly) or pick one from the library. It's best practice to try and find the photo you need in the library first, as it's easy to create many duplicates. Be careful, however, if you edit an image and use the replace function, it will replace every instance of the image on the whole site, so when replacing it's best to just upload a new image. 

After choosing an image and filling out the Title and Alt tags (if necessary), press submit to add the image to the paragraph. To get this image in HTML, switch to the plain text editor and you'll see a line like this:

![](https://github.com/evanmhm/ImpactStudioRedesign/blob/master/docs/add_media2.png)

This is the line you'll want to paste into your code, it tells Drupal to import an image when rendering the page. This image will be wrapped in a couple div's (see image below) to allow for text to be overlaid on images, which can sometimes be a hassle for css and js element targeting.

![](https://github.com/evanmhm/ImpactStudioRedesign/blob/master/docs/image_import.png)

While attributes like height and width can be changed through css selections like `.parent .image-holder img { ...` sometimes it's necessary to add an id or class to the image being imported. This can be done by adding your class or id to the attributes section at the end of the import line like so:

> [[..."attributes":{"height":2743,"width":4410,"**class**":"media-element file-default **my-special-class**","**id**":"**my-special-id**","data-delta":"11"}}]]

I have also included a (somewhat hacky) javascript snippet on some pages that removes the img element from the default Drupal parent divs, which may be useful in some scenarios to avoid weird styling errors from Drupal. For example, on the home page there's an image gallery that uses this script to simplify styling and remove invisible padding from the automatic Drupal elements.
```
$(!select image class!).each(function(){
	var parent = $(this).closest(!select desired parent!);
	parent.append($(this));
});

$("!parent! > .media").remove();
```

### Tips/notes

* Additional margin can be added to most paragraph types below the text editor (use this to align custom content with Drupal rich text editor content)
* Parallax image sections can be created with the "1 column background image" paragraph type with the option for Parallax selected in options below text editor
* I sometimes use the Body section (content is put before all paragraphs) to paste in css styling rules or javascript for the whole page. Especially useful in some pages like Portfolio to avoid redundancy and copy paste errors.
* Sometimes it can be hard to wrestle with the pre-made Drupal styling, but try to keep font types and colors consistent with OSU's design. Most common text elements already have Drupal styling (like h3 which is the orange block text)


