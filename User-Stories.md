## Images

**Post Food Images**
- As a user, I want to be able to post new food images so that my followers can see all the cool food I'm eating
  - [x] When I'm on `/images/new` route, I can submit a new image that will become part of my profile

**Viewing Food Images**
- As a user, I want to be able to view all the food images I posted on my profile page and home feed
  - [x] When I'm on the `/profile` route I can see a collection of all my posted images
  - [x] When I'm on `/images` route I can see my recently posted images mixed in with the images of people I follow
  - [x] When I'm on `/images/:image_id` route, I can see a single specific image

**Deleting Food Images**
- As a user, I want to be able to delete any of the food images I posted on the website
  - [x] When I'm on the `/profile` page, there is a delete button next to the photo.
  - [x] When I'm on the `/images` route, If I am the user that submitted the specific photo, a delete button will show

## Comments

**Posting a Comment**
- As a user, I want to comment on any of the images from the website so that I can interact with what other users have shared
  - [ ] When I'm on the `/images` page, I can post a comment on each individual posted image container
  - [ ] When I'm on the `/images/:imageId` page, I can post a comment on the image

**Viewing Comments**
- As a user, I want to be able to view all the comments I posted on my profile page and home feed
  - [x] When I'm on the `/images` route I can view my comments on any of the images I commented on
  - [x] When I'm on `/images/:imageId` route I can see my posted comment on that specific image

**Updating Comments**
- As a user, I want to edit my comment on any of the images I have already commented on so that I can change my mind on what I wanted to write
  - [x] When I'm on the `/images` page, I can edit a comment I have made on each individual posted image container by clicking an edit button and a popup edit form will appear
  - [x] When I'm on the `/images/:imageId` page,  I can edit a comment I have made on the image by clicking an edit button and a popup edit form will appear

**Deleting Comments**
- As a user, I want to delete my comment on any of the images I have already commented on so that I can change my mind on if I wanted to comment or not
  - [ ] When I'm on the `/images` page, I can delete a comment I have made on each individual posted image container by clicking a delete button
  - [ ] When I'm on the `/images/:imageId` page,  I can delete a comment I have made on the image by clicking a delete button

## Likes

**Creating a Like**
- As a user, I want to be able to like any image on the website to show that I appreciate the food photo posted by another user
  - When I'm on the `/images` page, on each individual photo container, I can press a heart that will turn red to indicate that I liked the image
  - When I'm on the `/images/:imageId` page, I can press a heart that will turn red to indicate that I liked the image

**Viewing a Like**
- As a user, I want to see the number of likes an image has to gauge its popularity
  - When I'm on the `/images` page, on each individual photo container, I can see how many likes a photo has.
  - When I'm on the `/images/:imageId` page, I can see how many likes a photo has.

**Undo a Like**
- As a user, I want to be able to un-like any of the image on the website in case I changed my mind or pressed the button accidentally 
  - When I'm on the `/images` page, on each individual photo container, I can press a heart that will go from red back to its original color to indicate that I un-liked the photo
  - When I'm on the `/images/:imageId` page, I can press a heart that will turn red that will go from red back to its original color to indicate that I un-liked the photo

## Follows

**Following Another User**
- As a user, I want to be able to follow another user to increase their follow count
  - When I'm on the `users/:userId` route, I can follow another user 

**Viewing Follows**
- As a user, I want to be able to view how many follows I or another user has
  - When I am on my profile page `/profile`, I can see how many people is following me and how many I am following
  - When I'm on the `users/:userId` route, I can see how many people are following that specific user and how many people that specific user is following

**Unfollowing a User**
- As a user, I want to be able to unfollow another user just in case I am not interested in that person anymore
  - When I'm on the `users/:userId` route, I can unfollow that user   
