# Welcome to the CMPUT404-project-socialdistribution wiki!

## Website Documentation

### URLs for logged out users
- **/posts/**
   - Shows all public posts
   - Gives user option to Signup or Login
- **/admin/**
   - Only directly accessible by the URL
   - Takes you to the login page for the admin panel
- **/accounts/register/**
   - Accessed by clicking the “Sign up” button.
   - Shows signup/registration form
- **/accounts/activation/**
   - Accessed when you register a new account
   - Always get redirected here until authenticated
- **/login/**
   - Accessed by clicking “Login” button
   - Shows login form
- **/service/docs/**
   - Only directly accessible by URL 
   - Only shows GET /service/posts and GET/POST /service/posts/{id}/comments/

### URLs for Logged in + Authenticated users
- **/**
   - Currently accessed by clicking “My Stream" 
   - Shows the visible posts of people I follow
- **/posts/**
   - Currently accessed by clicking “Social Distribution”
   - Shows all public posts currently on the node
- **/posts/add/**
   - Accessed by clicking “New Post” 
   - Shows an empty post template (that you fill in)
- **/posts/<post_id>/**
   - We are taken to this page when we publish a new post or edit a current post.
   - We are also taken to this page when we click “Read More” option on long post.
- **/posts/<post_id>/edit/**
   - Accessed by clicking “Edit” on the post
   - Shows editable version of previously filled in post template
- **/posts/<post_id>/comment/**
   - Accessed by clicking the “Add Comment” button below a post
   - Shows comment form
- **/posts/<post_id>/comments/**
   - No way to get here (just have to type the URL)
   - Shows all comments on particular post 
- **/author/**
   - Accessed by clicking “Find Local Authors” 
   - Shows all authors on the server. 
- **/author/find-remote/**
   - Accessed by clicking "Find Remote Authors"
   - Allows user to input a remote author profile's URL to get them
- **/author/<author_id>/** 
   - Accessed by clicking “Find Authors” then clicking that particular author
   - Shows selected author’s profile/bio
- **/author/<author_id>/posts/**
   - Shows all the author's posts that are visible to me
- **/friendrequests/**
   - Shows any friend requests you currently have
- **/accounts/<my_account_no>/**
   - Accessed by clicking “Update My Profile”
   - Allows logged in user to edit their profile
- **/service/docs/**
   - Only directly accessible by URL 
   - Shows service API Documentation
- **/logout/**
   - Where you are taken when you log out.
- **/admin/**
   - Only directly accessible by URL
   - Takes you to the login page for the admin panel