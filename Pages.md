## Pages
This page covers information about the files in this repo and how they are used on the website. 

#### File structure

- /LandingPage
    - **gallery.html**: Image+link gallery on top of page
    - **homeLinks.html**: new links on homepage
    - **staff-testimonial.html**: the staff testimonial boxes in middle of page
    - **goals.html**: old goal boxes on bottom of page
- /portfolio
    - **dev/incubate/pilot/scaleup/previous-investigations.html**: Contains initiative cards for each paragraph on the portfolio page
    - **portfoliobody.html**: Styling for cards to be pasted in body section of portfolio page
- /about
    - **currentTeam.html**: Current intern team on the about page
    - **bodycss.html**: Styling to be pasted in body of about page
    - **testimonial.html**: Styling and content for testimonial/quotes section on about page
    - **testimonial-scrolling.html**: A WIP version of testimonials that scroll
    - **employee-section.html**: The employee photos and descriptions at top of about page
    - **experience.html**: The Experience section (colored boxes)
- /InitiativeTeams
    - **(initiative).html**: Contains the team photos for individual initiative pages
    - **TeamStyling.html**: Styling for team photos, pasted on top of initiative pages with teams
- **members.html**: Contains team member photos for OSU Innovators page
- **image-header-styling.html**: Pasted in body on a lot of pages to style the white text over parallax sections
- /StrategicAlignment: older version of portfolio page
- /docs: images for the repository's wiki

### Landing Page
This page currently is using 3 sections in this repository: gallery, homeLinks, and staff-testimonial.

gallery.html holds the code for the image gallery on the top of the page. In div.gallery (div with class gallery) there are 4 div.slides holding drupal image imports with added classes "slideimg" which is done by editing the drupal import line as so:

..."attributes":{"height":2743,"width":4410,"class":"media-element file-default **slideimg**",**"id":"slide-0"**,...

The line above is specifically for the first slide in the gallery because the id:slide-0 is added. Div.gallery-content holds the text and links that float over the images, each labeled with id="caption#" to denote the slide order. Finally div#dots-container (div with id=dots-container) holds the dots on the bottom of the gallery which move to a specific slide using onclick="showSlide(#)." The javascript below the styling handles the changing of slides using jQuery and sets the links for the captions. (Future improvement: move links to html instead of js)


homeLinks.html holds code for the 6 square link boxes, which are pretty simple. This element uses a simple css grid system split into 12 columns (like bootstrap). The cards collapse on certain screen sizes by changing their grid-column: span 6 (1/2 of the 12 columns) to grid-column: span 4 (1/3 of width). This convention is used on most elements that are in a grid. Notably the imported images are all cropped 350x350px for sizing reasons and to decrease load times. No special classes are needed in the image import statements. Div.card-gradient is the translucent effect on the top of the cards. Cards have a slight increase in the css box-shadow on hover. 

staff-testimonial.html is a copy of about/testimonial.html for the staff testimonials on home page. For more, see the about section on this page. 

### Portfolio
portfoliobody.html contains the styling to be pasted in the header of the portfolio page. This gives style to the initiative cards inside the other files which are meant to be pasted in their respective sections on the portfolio page. Each card has an image header which have a similar aspect ratio as most header images from the individual initiative pages, however they're scaled down for load times. They have a title, short description, and a div.btn-wrapper which holds an ``<a>``` element which links to their respective individual pages.

### About
The about page starts with the bodycss.html being pasted in the body section, which contains styling for the parallax section and imports for bootstrap (for the future scrolling testimonials). The employee-section.html holds the text and minor styling for Jesse and Rich on the top of the page. 

CurrentTeam.html holds the grid of headshots and descriptions for the current team members on the about page. This uses the standard 12 column grid setup (collapses down for smaller screen sizes as well) and a ```border-radius: 50%``` on the images for the circular headshots. Each div.profile is a standard layout for all profiles (also on the innovators/members page). 

testimonial.html uses the grid system as well to display multiples of 3 testimonial cards. In these cards there is a div.card-left and div.card-right in which there is the headshot and text, respectively. There is copied JS at the bottom to remove the img items from their drupal containers (which add weird padding and issues). testimonial-scrolling.html is a WIP file that uses a bootstrap carousel to slide between pages of testimonials. This could also be achieved with a simple ```overflow-x: scroll``` on the container that holds the cards, but it's not as fancy.

Finally, the experience.html file holds the experience section which is just a 2x2 grid (4x1 on xl screens, 1x4 on mobile) which are colored differently using ```style="background-color:#"``` in each box. These colors are from the OSU color pallet to align the design with OSU's style guidelines.

### /InitiativeTeams
These pages hold the team sections for all of the individual initiative pages. They use the 12 column grid setup (3 across on lg screen, 2 md, 1 mobile) and a little styling to size the images. This styling is in the TeamStyling.html file, which should be pasted in the body section of the individual initiative page. Otherwise, not much to note besides the div.profile elements following the same design pattern as the innovators/members page

### members.html
This page holds all of the members on the Innovators page. Again, the 12 column grid is used and the same div.profile elements to hold the text. At the top there is a JS script to export all of the text information on the page. It is printed to the web inspector's console and from there can be copied into an excel sheet. See the page about the Innovators Export Tool for more information on how to use the tool with excel.

### image-header-styling.html
This contains the styling for the text on top of the parallax image headers. It removes a transparent background from the text and colors it white. This should work for most pages, however the "Subscribe to our eNewsLetter" section needs special styling which is pasted in the body of the home page.
