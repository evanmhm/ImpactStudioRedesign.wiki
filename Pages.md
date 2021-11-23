## Pages
This page covers information about the files in this repo and how they are used on the website. 

#### File structure

- /LandingPage
    - **gallery.html**: Image+link gallery on top of page
    - **homeLinks.html**: new links on homepage
    - **staff-testimonial.html**: the staff testimonial boxes in middle of page
    - **goals.html**: old goal boxes on bottom of page
- /InitiativeTeams
    - **(initiative).html**: Contains the team photos for individual initiative pages
    - **TeamStyling.html**: Styling for team photos, pasted on top of initiative pages with teams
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

### About


