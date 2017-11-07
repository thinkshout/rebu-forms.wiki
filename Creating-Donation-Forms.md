## Overview
This documentation allows RebuildingTogether to update donation pages with embedded Form Assembly Forms without losing the custom theming of the form. It's important that this process is followed each time a donation form is added or updated. The Drupal WYSIWYG editor will alter the embedded form code each time the page is edited and following this procedure will allow you to retain the correct theming.  

## Copy source code each time you edit
1. Always copy from the source code. If the page is edited, Drupal strips the markup from the page automatically. The source code for the form is located [here](https://github.com/thinkshout/rebu-forms/blob/master/donation.html). 

![](https://user-images.githubusercontent.com/543800/32511054-7d91013c-c3a7-11e7-9735-5fe2dceee250.png)

Click "Raw" so you get the plain text version of the HTML markup.
![](https://user-images.githubusercontent.com/543800/32511049-79474064-c3a7-11e7-95f0-87582e9fb8ea.png)

2. Add your image and text to the body field in the Drupal Site. 

![](https://user-images.githubusercontent.com/543800/32511049-79474064-c3a7-11e7-95f0-87582e9fb8ea.png)

3. Make sure the text format below the body field shows "Full HTML." Then click the "Source" button on the wysiwyg editor.

![](https://user-images.githubusercontent.com/543800/32511047-77e83b9c-c3a7-11e7-98f5-a6a5fb1dce5c.png)

4. Paste the source code from step 1 below the markup for your image and your text. Do not click source again or it will alter your markup.

![](https://user-images.githubusercontent.com/543800/32511041-747e4942-c3a7-11e7-9473-055e37d98d44.png)

5. Check the publishing options at the bottom of the page. Click "Save" when you are ready to publish. Any time the Drupal page is edited and needs to be saved, the source code for the donation form will have to be copied back to Drupal. 