# Sprint 2

“Well done is better than well said.” – Benjamin Franklin

**Goal:** Focus on site functionality from the user perspective. Aesthetics, ease of use, functioning UI features are top priority. Spend the bulk of our time and attention in this sprint to create something shippable, even if not complete. 

---

**Sprint 2 Planning Meeting 10.17.19**  
During the Sprint 2 planning meeting, the team went back to mock-ups of the site to better identify and define items for the product backlog and decide which items should be added to Sprint 2. Those items are defined and broken down into smaller tasks (detailed below). Team capacity for Sprint 2 is 42 man-hours.

One of the bigger problems facing the team was a reversed decision on the database tasks. The database solution from Sprint 1, a local server, is no longer acceptable after a change in responsibilities for database creation, scripting, and testing. Moving forward, there will be two databases – one for textbooks and a second for customer information, images, and reviews. Ideally, this will be resolved in Sprint 3.

CSS and UI will be a major focus of Sprint 2 so that the team has a neater product at the end of the sprint that is acceptable to ship/test, even if further work is needed. The team will hold two scrum meetings during the sprint. 

## Issues
### [Ease of Use] (https://github.com/WSU-4110/Swap-Book/issues/34)
- [ ] Identify color palette for site aesthetic
- [ ] Design website components and UI for site using Bootstrap or similar framework

### [About Us] (https://github.com/WSU-4110/Swap-Book/issues/11)
- [ ] Create description of site services, mission, and goals
- [ ] Add description to about.html page

### [Navigation Menu] (https://github.com/WSU-4110/Swap-Book/issues/35)
- [ ] Design navigation menu separate from user menu
- [ ] Design and implement menu layout and links
- [ ] Research scripting (PHP?) options for navigation vs. static HTML

### [User Review] (https://github.com/WSU-4110/Swap-Book/issues/9)
- [ ] Research and identify database needs to store and display user reviews
- [ ] Research and identify method to link review table to user swap history 
- [ ] Implement first version of review display on user profile page
- [ ] Design and implement pop-up to enter reviews

### [Profile Pages] (https://github.com/WSU-4110/Swap-Book/issues/37)
- [ ] Design profile page layout
- [ ] Research and identify database needs to store and display profile photos
- [ ] Develop script to connect user information and display appropriately
- [ ] Develop script to query transaction database for books available

### [Manage Account] (https://github.com/WSU-4110/Swap-Book/issues/36)
- [ ] Design account management page layout and contents
- [ ] Develop script to update user’s name
- [ ] Develop script to update user’s password – must include confirmation of matching new password and authentication of current password
- [ ] Research and identify removing account from database – auto or sends email to dev team?

### [Sign-In/Authentication] (https://github.com/WSU-4110/Swap-Book/issues/16)
- [ ] Design sign-in page layout
- [ ] Research and identify authentication with server
- [ ] Develop script to authenticate access
- [ ] Develop script to change site availability based on login status


### [Site Skeleton] (https://github.com/WSU-4110/Swap-Book/issues/17)
- [ ] Update index to landing page, move search bar to active user home page
- [ ] Add files for an missing pages needed for navigation and user menu linking