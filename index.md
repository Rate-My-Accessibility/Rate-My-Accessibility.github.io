<h1 align="center">Table of Contents</h1>

<ul>
  <li><a href="#overview">Overview</a></li>
  <li><a href="#userGuide">User Guide</a></li>
  <li><a href="#communityFeedback">Community Feedback</a></li>
  <li><a href="#developerGuide">Developer Guide</a></li>
  <li><a href="#developmentHistory">Development History</a></li>
  <li><a href="#contactUs">Contact Us</a></li>
</ul>

<h1 id ="overview" align="center">Overview</h1>

Accessibility is an important part of creating an inclusive and welcoming environment for everyone at the University of Hawaiʻi campuses. Features such as elevators, wheelchair ramps, accessible parking spaces, and pathways help students, faculty, and visitors navigate campus safely and comfortably. However, not all accessibility features are easy to locate, and their conditions may vary across campus. Some may be difficult to use, poorly maintained, or not widely known, making it challenging for individuals to find accessible routes and facilities.

Our project aims to address these issues by creating an interactive accessibility rating map that allows students and other campus members to locate, review, and rate accessibility features throughout the UH campuses. By sharing their experiences, users can help others identify reliable accessibility options while also highlighting areas that need improvement. Through community participation, this map will provide useful information about campus accessibility and encourage improvements that make UH campuses more accessible and inclusive for everyone.

Unlike traditional campus maps, Rate My Accessibility provides community-driven information about the quality, condition, and usability of accessibility features rather than simply displaying their locations. Through its interactive map, AccessScore rating system, feature-specific reviews, and user-submitted photographs, the application provides a more comprehensive understanding of campus accessibility based on the experiences of actual campus users.

In summary, Rate My Accessibility is an application that allows users to: 
<ul>
  <li>Register an account using a verified UH System email address.</li>
  <li>Browse reviews of accessibility features across the UH Manoa Campus.</li>
  <li>Add a personal review on one or more accessibility feature.</li>
</ul>
<hr>

<h1 id="userGuide" align="center">User Guide</h1>

Here's a quick introduction to the various pages you'll see on the website and how to get started with using the Rate My Accessibility application.

<h3>Landing Page:</h3>
Upon opening the webpage, the user will be met with a landing page that currently looks like this:

<img src="docs/landingPageM2.png">
<img src="docs/uhm-rma-landing2.png">

A dedicated navigation bar includes links to an About Us and Contact Us page, a Browse Reviews link that provides non-signed-in and/or unregistered users to freely browse reviews on different accessibility features, and a dedicated sign-in and sign-up button. 

As the user scrolls through the landing page, there is a carousel that briefly explains how the website works, several advertising banners, and a testimonies carousel. 

The footer allows the user to navigate the privacy, terms and conditions, and accessibility pages. 

Users are only allowed to view the campus map and create a personal review if they have registered an account using a verified UH System email.

<h3>Account Creation Process (Sign-in/Sign-up Pages):</h3>

<img src="docs/signUpPageM2.png">

Upon signing up with a verified school email and appropriate password at least 6 characters long, you will be prompted to also input a verification code that the user will receive via email in roughly 5 seconds. This finalizes the account creation process. 

Password accessibility includes an "eye" icon that allows the user to view what they have entered in the password textbox. 
Here is what the verification code email looks like:

<img src="docs/uhm-rma_verificationEmailExample.png">

You will be able to change your password after initial account creation:

<img src="docs/changePasswordPageM2.png">
<img src="docs/forgotPasswordPageM2.png">

<h3>Index Pages (Browse Reviews):</h3>

On the browse reviews page, the user is able to browse all accessibility features on the current list page to view their AccessScore values, see representative images, and open their individual pages to add personal reviews. The page includes a filtering component that filters accessibility features by location and type. 

<img src="docs/accessFeaturesPageM2.png">

<h3>About Us Page:</h3>
The About Us page explains our team's mission, motivation, and future plans: 

<img src="docs/aboutUsPageM2.png">

<h3>Contact Us Page:</h3>
The Contact Us page will give the user a way to contact the current administrators of the website:

<img src="docs/contactUsPageM2.png">

<h3>Map Page</h3>

The dedicated accessibility map allows users to search directly for a accessibility feature and add a review. By selecting a location icon on the map, a sidebar will appear, providing the necessary guidance to interact with the review component and create a review. A features sidebar on the right-hand side of the map page allows the user to filter accessibility features by keyword, location, and type. 

<img src="docs/uhm-rma-mapExample.png">

<h3>Add Review</h3>
This is an example of what the add Review form will look like:

<img src="docs/uhm-rma-addReviewExample.png">

The Add Review pill contains several factors such as cleanliness and speed of feature that the user can rate (from 1-10) on. Furthermore, the user can also upload an image to show the current status of the feature.

<h3>Browse Reviews</h3>
You can also browse all your reviews:

<img src="docs/listReviews.png">

<h3>Adding Suggestions Page</h3>

You can suggest a new accessibility feature, and it can be reviewed by an admin:

<img src="docs/AddSuggestionPageExample.png">

<hr>

<h1 id ="communityFeedback" align="center">Community Feedback</h1>

During the development of Rate My Accessibility, our team collected feedback from campus users through user testing and an online survey.

<h3>Positive Feedback</h3>

[Summarize positive feedback received from users.]

<h3>Suggestions for Improvement</h3>

[Describe suggestions and issues identified by users.]

<h3>Changes Based on Feedback</h3>

[Explain how the development team addressed
the feedback received.]

<h3>Feedback Survey</h3>

User feedback is gladly appreciated and helps us immensely! You can fill out a survey linked below for any comments or suggestions and general performance questions. Furthermore, our contact page on the application itself has an email address if you want to contact us directly. 
[Rate My Accessibility Survey](https://forms.gle/L2ZAySJ9PkaoMnmc7) 

<hr>
<h1 id="developerGuide" align="center">Developer Guide</h1>
Developers can run the application locally following these steps: 

1. Install [PostgreSQL](https://www.postgresql.org/) and create a database for your local application:

```
$ createdb nextjs-application-template
```

2. Clone the Rate My Accessibility repository template

```
$ git clone https://github.com/Rate-My-Accessibility/Rate-My-Accessibility-Application.git

$ cd Rate-My-Accessibility-Application
```

3. Install Javascript code packages and dependencies using [npm](https://www.npmjs.com/) 

```
$ npm install
```

4. Create a local .env file by renaming the sample.env to .env and updating the DATABASE_URL to match your PostgreSQL setup.

5. Run the database migrations with:
```
$ npx prisma migrate dev
```
6. Generate the Prisma client using:
```
$ npx prisma generate
```
7. Seed the database:
```
$ npm run seed
```
8. Finally, start the development server:
```
$ npm run dev
```

If all goes according to plan, the app will be running locally at: http://localhost:3000

<h3>Deploying the Application</h3>

Rate My Accessibility is deployed using Vercel.
To deploy your own instance of the application,
follow these steps:

1. Create an account on Vercel.
2. Import the Rate My Accessibility GitHub repository.
3. Configure a production PostgreSQL database.
4. Add the required environment variables in the
   Vercel project settings.
5. Configure the email verification and image
   storage services.
6. Apply the production database migrations using
   `npx prisma migrate deploy`.
7. Generate the Prisma client as part of the
   installation or build process.
8. Deploy the application through Vercel.
9. Configure a custom domain if desired.
10. Verify that authentication, email verification,
    image uploads, and database operations work
    correctly in production.

<hr>

<h1 id="developmentHistory" align="center">Development History</h1>

Throughout development, our team created milestones for each development phase in order for us follow through on tasks and create a streamlined project. 

<h3>Milestone 1</h3>
During Milestone 1, our team focused on establishing the foundation of the Rate My Accessibility application. This included setting up the GitHub organization, configuring the initial Next.js application, establishing the database structure, and creating the initial user interface. Our team also identified the primary accessibility features and functionality that would be implemented throughout the project.

[Milestone 1 Project Page](https://github.com/orgs/Rate-My-Accessibility/projects/1)

<h3>Milestone 2</h3>

For Milestone 2, our team focused on implementing the application's primary functionality. Development efforts included the interactive accessibility map, accessibility feature listings, user authentication, and the review and rating system. Our team also worked on improving navigation and the overall appearance of the application to provide a more intuitive user experience.

[Milestone 2 Project Page](https://github.com/orgs/Rate-My-Accessibility/projects/3/views/1)

<h3>Milestone 3</h3>

Finally, for Milestone 3, our team focused on refining the application and preparing it for public use. Improvements included enhanced map filtering, improvements to the user interface, account verification, accessibility feature suggestions, and responsive design. Our team also focused on resolving bugs, testing application functionality, improving documentation, and finalizing the production deployment through Vercel.

[Milestone 3 Project Page](https://github.com/orgs/Rate-My-Accessibility/projects/5/views/1)

[![Rate My Accessibility CI](https://github.com/Rate-My-Accessibility/Rate-My-Accessibility-Application/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Rate-My-Accessibility/Rate-My-Accessibility-Application/actions/workflows/ci.yml)

<h3>Project Links</h3>

Here are our current project links to the repository and various documentation:

  [Github Organization](https://github.com/Rate-My-Accessibility) 
  
  [App Repository](https://github.com/Rate-My-Accessibility/Rate-My-Accessibility) 
  
  [Documentation Repository](https://github.com/Rate-My-Accessibility/Rate-My-Accessibility.github.io) 
  
  [Documentation Site (this page)](https://rate-my-accessibility.github.io) 


<h3>Team Contract</h3>

The team contract ensures than everyone does their fair share of work throughout the project.

[Our signed team contract](https://docs.google.com/document/d/1PwLfdrM0iN4LY57Lhffm3X8wBJvDrR92dHVqINEadZ0/edit?usp=sharing).

<h3>Deployment</h3>

[Vercel Deployment](https://rate-my-accessibility-application.vercel.app)

Custom domain at [uhm-rma.com](https://www.uhm-rma.com)


<h1 id="contactUs" align="center">Contact Us</h1>
If you have any questions or concerns regarding the Rate My Accessibility application, please reach out to any one of the team members:
<ul>
  <li>Mace Mori (mmori6@hawaii.edu)</li>
  <li>Donovan Tapper (tapperd@hawaii.edu)</li>
  <li>Maximo Vicente (maximovi@hawaii.edu) </li>
  <li>Ian Kubo (iank9@hawaii.edu)</li>
  <li>Nathan Leung (nathankl@hawaii.edu) </li>
</ul>
