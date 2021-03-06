# Fast install

If you download all the repo you gonna get 2 folders `css` `scss` and one `index.html` file
U can execute the `index.html` on your browser and get a preview of the icons or develop your webpage from scrap in that index.html

# Recommended install

U can download the `_smicons.scss` from de release or the repo, you can use this file in other .scss file just like `styles.scss`

Imagine you have a `styles.scss` in a folder, move the `_smicons.scss` to the same folder and write

`@use "smicons";`

And it's ready to use, now you can use a normal `sass --watch` command and the SASS Pre Processor gonna convert the .scss file to .css and the new code of the icons gonna apear in the .css file

Now you can add the icons to your HTML file using this lines in the place you want to put the buttons

`
        <div id="iconsdiv">
            <button class="buttonsocialmedia"><i id="twitter-icn" class="fab fa-twitter"></i></button>
            <button class="buttonsocialmedia"><i id="instagram-icn" class="fab fa-instagram"></i></button>
            <button class="buttonsocialmedia"><i id="linkedin-icn" class="fab fa-linkedin"></i></button>
            <button class="buttonsocialmedia"><i id="facebook-icn" class="fab fa-facebook"></i></button>
        </div>`

