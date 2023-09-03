<!-- this is a comment: anything between a "not arrow" and "end arrow" don't show up but exist" -->
<!-- Show how to build a heading and add the headers for the design -->
<!-- the *** = add a horizontal line to split these up -->
# This is an example of a design artifact for wireframes, class diagrams, and to be used for other artifacts.

***

<!-- Heading one contains the initial wireframe, you add heading using "#" at the start of the line or the "h1" to "h3" above -->
<!-- # = heading number (so ### = h3) -->
# Initial Wireframe sketch
Below is a draft sketch of the UI (wireframe mockup):
<!-- We'll link to our diagram in the diagrams folder within our repository -->
![Wireframe for mobile app conversion](https://github.com/RequirementsEngineeringTemplate/System-Analysis-Project/blob/main/diagrams/wireframe_example.jpg)

<!-- ## = Heading 2 just like Word but made for websites to render -->
<!-- using 1. and then each other number sets up a numbered list (use * for bullet-points) -->
## List of essential functions
A review of the existing website with feedback from the student body, provided the following 4 essential functions of the homepage.
1. Navigation: Such as a menu or links, to help users find the information or services they are looking for easily.
2. Search Functionality: Including a search bar allows users to quickly search for specific content or products on the website.
3. Content Highlights: The homepage should showcase key content or featured products, services, or announcements to grab the visitors' attention and encourage exploration.
4. Contact Information: Display essential contact information, such as phone numbers, email addresses, or a contact form, to facilitate communication between users and the website's administrators.

<!-- Now we'll add the issues from web to mobile: underscore (_) = italic whatever between, double (__) = bold it or just use the menu -->
## Changes made to convert functions
Converting certain elements of the university's website into a mobile app presents several challenges. One of the primary concerns is ensuring a seamless user experience across different devices and screen sizes. While the website may have been designed with desktop users in mind, the mobile app must adapt to smaller screens without compromising functionality or readability. Additionally, mobile apps require different navigation patterns and interactions compared to websites. Hence, redesigning and optimizing the user interface for touch-based interactions is crucial. Furthermore, integrating features like push notifications, location-based services, and offline functionality, which are common in mobile apps, can be complex and may not have direct counterparts on the website. 

<!-- finally we'll add the removed items -->
<!-- you can combine the 1. list with the * list to get sublists (use 4 spaces to denote the sublist) -->
## Items removed from the homepage
<!-- see list (1.) new line then 4 spaces and * give you a sublist -->
1. 3 of the 5 "apply now" buttons
    * Due to the small screen size we only kept the essential so it doesn't seem like we're just shouting at people
2. Large Images and Sliders 
    * They are removed or reduced in size to save screen real estate and improve page load times. They can be considered non-essential as they often don't convey critical information.
3. Secondary Navigation Menus
    * Sub-menus are hidden behind a collapsible menu icon to declutter the homepage. These menus can be considered non-essential because they contain links to less frequently accessed pages.
4. Event calendars, news feeds
    * These are removed from the homepage as they are not deemed essential for the immediate needs of mobile users. Users can access these features through dedicated pages or links.
5. Large Embedded Videos
    * Large embedded videos are omitted from the homepage due to space constraints and to avoid hindering page load times. Instead, links or thumbnails can be provided to access videos on dedicated pages.

No other items were removed from the initial mockup.

***

<!-- now you'll add your (draft) class diagram here with the sections referenced in class -->
![Initial Wireframe](https://github.com/nhinguyen0110/System-Analysis-Project/blob/6f594660301114ae2f3e2c80b7f6b4896072a86c/diagrams/wireframes.png)