# 🧑‍💻 Users
## Sign up
 - As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
   - When I'm on the /signup modal:
      - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
   - When I enter invalid data on the sign-up form:
      - I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

## Log in
 - As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
   - When I'm on the /login modal:
      - I would like to be able to enter my email and password on a clearly laid out form.
      - I would like the website to log me in upon successful completion of the lob-up form.
   - When I enter invalid data on the log-up form:
      - I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).

## Log out
 - As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
   - While on any page of the site:
      - I can log out of my account and be redirected to a page for all businesses.
      - I can easily log out to keep my information secure.

# 📁 Projects
## Create Projects
 - As a logged in user, I want to be able to create a project when I'm on the / page.
   - When I'm on the / page:
      - I can create and submit a new Project.

## View Projects
 - As a logged in and logged out user, I want to be able to view all projects listed within the site.
   - When I'm on the / page:
      - I can view the project with most pledges.
      - I can view the most recent projects 
   - When I'm on the /projects/:id page:
      - I can view the content of the Projects

## Update Projects
 - As a logged in user and owner of the project, I want to be able to update my project.
   - When I'm on the /project/:id page:
      - I can access a modal form to edit and update my project.
      - I can access a modal form to add more images to my project.

## Delete Projects
 - As a logged in user and owner of the project, I want to be able to delete my project.
   - When I'm on the /project/:id page:
      - I can click on delete button to remove my project.
      - All pledges which are associated with the projects will be deleted along with the projects

# 🎖️ Pledges
## Create Pledges
 - As a logged in user and owner of the project, I want to be able to create pledges for my project.
   - When I'm on the /project/:id page:
      - I can click on add pledges button to create pledges for my project.

## View Pledges
 - As a logged in and logged out user, I want to be able to view pledges of the project.
   - When I'm on the /project/:id/pledge page:
      - I can view the pledges of the project.

## Update Pledges
 - As a logged in user and owner of the project, I want to be able to update/edit pledges of the project.
   - When I'm on the /project/:id/pledge page:
      - I can update/edit the pledges of the project.

## Delete Pledges
 - As a logged in user and owner of the project, I want to be able to delete pledges of the project.
   - When I'm on the /project/:id/pledge page:
      - I can delete the pledges of the project.

## Choose Pledges
 - As a logged in user and not owner of the project, I want to be able to back the project by adding pledges to my list.
   - When I'm on the /project/:id/pledge page:
      - I can choose the pledges of the project and view it in my list.

# 💬 Comments
## Create Comments
 - As a logged in user and not owner of the project, I want to be able to write comments the project.
   - When I'm on the /project/:id page:
      - I can click on add comments button to add a comment to the project.

## View Comments
 - As a logged in and logged out user, I want to be able to view all comments of the project.
   - When I'm on the /project/:id page:
      - I can view all comments of the project.

## Update Comments
 - As a logged in user and not owner of the project, I want to be able to update my comments.
   - When I'm on the /project/:id page:
      - I can update/edit my comments.

## Delete Comments
 - As a logged in user and not owner of the project, I want to be able to delete my comments.
   - When I'm on the /project/:id page:
      - I can delete/remove my comments.

# 💳 Payment Methods
## Create Payment Methods
 - As a logged in user, I want to be able to add payment methods to my wallet.
   - When I'm on the / page:
      - I can click on my wallet button to open my wallet.
      - I can click on add payment methods to add cards to my wallet.

## View Payment Methods
 - As a logged in user, I want to be able to view all payment methods in my wallet.
   - When I'm on the / page:
      - I can click on my wallet button to open my wallet and view all my payment methods.

## Update Payment Methods
 - As a logged in user, I want to be able to update payment methods in my wallet.
   - When I'm on the / page:
      - I can click on my wallet button to open my wallet and update my payment methods.

## Delete Payment Methods
 - As a logged in user, I want to be able to delete payment methods in my wallet.
   - When I'm on the / page:
      - I can click on my wallet button to open my wallet and delete my payment methods.

## Use Payment Methods
 - As a logged in user, I want to be able to use payment methods in my wallet to make a payment for my pledges/rewards.
   - When I'm on the /project/:id/pledge page:
      - I can use payment methods in my wallet to make a payment for the pledge I choose.
