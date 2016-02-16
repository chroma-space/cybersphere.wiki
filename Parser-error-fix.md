# How to fix the parser error

## The background and how to recreate the problem
In the editor in prose.io for each page, there is a metadata editor. In this, you are given the option to include jpgs, videos, pngs or panoramas. What should happen is that any of these elements that you choose not to include should not be added to the final html of the page. What actually happens is that the parser adds broken paths to files with no names. So if you do not have, for example, a jpg on a page, rather than just not requesting a jpg, the parser will instead add a line looking for: http://chroma.space/assets/images/.jpg 

## How to manually fix this problem