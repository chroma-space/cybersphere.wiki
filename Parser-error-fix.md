# How to fix the parser error

## The background and how to recreate the problem
In the editor in prose.io for each page, there is a metadata editor. In this, you are given the option to include jpgs, videos, pngs or panoramas. What should happen is that any of these elements that you choose not to include should not be added to the final html of the page. What actually happens is that the parser adds broken paths to files with no names. So if you do not have, for example, a jpg on a page, rather than just not requesting a jpg, the parser will instead add a line looking for: http://chroma.space/assets/images/.jpg 

## How to manually fix this problem
We've tried to contact the guys at prose.io, and hopefully there will be a better solution. For now, there seems to be little that can be done to get around this by way of an actual fix, so instead a workaround must be used. 

Any time you edit the metadata of a page, and once all of your edits are complete (as you only want to do this once for each time you edit things), you have to go to the Github version of the files and edit them there, and not in the prose.io editor.

For example, if you edit a project, you will want to look at the page for the edited project in:
https://github.com/chroma-space/cybersphere/tree/gh-pages/_posts/projects

Once the required file has been located, click the Edit this page icon (a pencil) to edit the actual file. 

At the top of the file, there will be the section created by the prose.io metadata editor, which is where our fault lies.

Below is an example of a broken metadata set from a page that requires an image, and not a video, png or panorama.

categories: projects  
layout: post  
published: true  
title: Insula  
"invert-nav": false  
date: "2015-07-08"  
description: "ecology, haptic, VR"  
slug: insula  
"video-pause": false  
"play-once": false  
video_mute: false  
jpg: 016insula/insula_body  
index: 16  
thumbnail: "thumbnail-insula.jpg"  
png: ""  
video: ""  
panorama: ""  
"panorama-poster": ""  
"panorama-longitude-speed": 0.01  
"panorama-user-control": false  
"splash-description": ""  
"index-image": ""  
"banner-align": top  

We can see in this list that several items have empty values, such as png: "", or video: "". Delete any line with an empty value. Also, if any of the values seem to be unnecessary for the element type, you can delete those too. video_mute: false will not be needed in a page with no video, for example.

The metadata section for the above, with all video, png and panorama lines removed is reduced to:

categories: projects  
layout: post  
published: true  
title: Insula  
"invert-nav": false  
date: "2015-07-08"  
description: "ecology, haptic, VR"  
slug: insula  
jpg: 016insula/insula_body  
index: 16  
thumbnail: "thumbnail-insula.jpg"  
"banner-align": top  

Save this change, and, after a few minutes, the now corrected page should appear in the site. If anything goes wrong, just try some different combinations of deleting lines from the file until it works! 