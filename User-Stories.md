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
   - When I'm on the /projects/:id page:
      - I can access a modal form to edit and update my project.

## Delete Projects
 - As a logged in user and owner of the project, I want to be able to delete my project.
   - When I'm on the /projects/:id page:
      - I can click on delete button to remove my project.

# 🎖️ Pledges
## Create pledges
 - As a logged in user and owner of the project, I want to be able to create pledges for my project.
   - When I'm on the /projects/:id page:
      - I can click on add pledges button to create pledges for my project.
      - All pledges which are associated with the projects will be deleted along with the projects

## View pledges
 - As a logged in and logged out user, I want to be able to view pledges of the project.
   - When I'm on the /projects/:id/pledges page:
      - I can view the pledges of the project.
 - As a logged in user and not owner of the project, I want to be able to back the project by adding pledges to my list.
   - When I'm on the /projects/:id/pledges page:
      - I can add the pledges of the project to my list.

## Update pledges
 - As a logged in user and owner of the project, I want to be able to update/edit pledges of the project.
   - When I'm on the /projects/:id/pledges page:
      - I can update/edit the pledges of the project.

## Delete pledges
 - As a logged in user and owner of the project, I want to be able to delete pledges of the project.
   - When I'm on the /projects/:id/pledges page:
      - I can delete the pledges of the project.
 - As a logged in user and not owner of the project, I want to be able to delete/remove pledges from my list.
   - When I'm on the /projects/:id/pledges page:
      - I can remove the pledges from my list.