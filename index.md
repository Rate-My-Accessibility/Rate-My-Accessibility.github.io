

<h1 align="center">Overview</h1>

Accessibility is an important part of creating an inclusive and welcoming environment for everyone at the University of Hawaiʻi campuses. Features such as elevators, wheelchair ramps, accessible parking spaces, and pathways help students, faculty, and visitors navigate campus safely and comfortably. However, not all accessibility features are easy to locate, and their conditions may vary across campus. Some may be difficult to use, poorly maintained, or not widely known, making it challenging for individuals to find accessible routes and facilities.

Our project aims to address these issues by creating an interactive accessibility rating map that allows students and other campus members to locate, review, and rate accessibility features throughout the UH campuses. By sharing their experiences, users can help others identify reliable accessibility options while also highlighting areas that need improvement. Through community participation, this map will provide useful information about campus accessibility and encourage improvements that make UH campuses more accessible and inclusive for everyone.

In summary, Rate My Accessibility is an application that allows users to: 
<ul>
  <li>Register an account using a verified UH System email address.</li>
  <li>Browse other user reviews of accessibility features across the UH Manoa Campus.</li>
  <li>Add a personal review on one or more accessibility features.</li>
</ul>

<hr>

<h1 align="center">Project Links</h1>

Here are our current project links to the repository and various documentation:

  [Github Organization](https://github.com/Rate-My-Accessibility) 
  
  [App Repository](https://github.com/Rate-My-Accessibility/Rate-My-Accessibility) 
  
  [Documentation Repository](https://github.com/Rate-My-Accessibility/Rate-My-Accessibility.github.io) 
  
  [Documentation Site (this page)](https://rate-my-accessibility.github.io) 

<hr>

<h1 align="center">Team Contract</h1>

The team contract ensures than everyone does their fair share of work throughout the project.

[Our signed team contract](https://docs.google.com/document/d/1PwLfdrM0iN4LY57Lhffm3X8wBJvDrR92dHVqINEadZ0/edit?usp=sharing).

<hr>

<h1 align="center">Deployment</h1>

[Vercel Deployment](https://rate-my-accessibility-application.vercel.app)

Custom domain at [uhm-rma.com](https://www.uhm-rma.com)

<hr>

<h1 align="center">User Guide</h1>

Here's a quick introduction to the various pages you'll see on the website and how to get started with using the Rate My Accessibility application.


<strong>Landing Page:</strong> Upon opening the webpage, the user will be met with a landing page that currently looks like this:

<img src="docs/landingPageM2.png">
<img src="docs/uhm-rma-landing2.png">

A dedicated navigation bar includes links to an About Us and Contact Us page, a Browse Reviews link that provides non-signed-in and/or unregistered users to freely browse reviews on different accessibility features, and a dedicated sign-in and sign-up button. 

As the user scrolls through the landing page, there is a carousel that briefly explains how the website works, several advertising banners, and a testimonies carousel. 

The footer allows the user to navigate the privacy, terms and conditions, and accessibility pages. 

Users are only allowed to view the campus map and create a personal review if they have registered an account using a verified UH email.


<h3>Account Creation Process</h3>

<img src="docs/signUpPageM2.png">

<strong>Register Page: </strong>Upon signing up with a verified school email and appropriate password at least 6 characters long, you will be prompted to also input a verification code that you will receive via email in roughly 5 seconds. This finalizes the account creation process. Password accessibility includes an eye icon that allows the user to view what they have entered in the password textbox. 
Here is what the verification code email looks like:

<img src="docs/uhm-rma_verificationEmailExample.png">

You will be able to change your password after initial account creation:

<img src="docs/changePasswordPageM2.png">
<img src="docs/forgotPasswordPageM2.png">

<h1 align="center">Browse Reviews Page</h1>

On the browse reviews page, the user is able to browse all accessibility features on the current list page to view their AccessScore values, see representative images, and open their individual pages to add personal reviews. The page includes a filtering component that filters accessibility features by location and type. 

<img src="docs/accessFeaturesPageM2.png">

An example of a About Us page that explains why our team's mission, motivation, and future plans: 

<img src="docs/aboutUsPageM2.png">

An example of a Contact Us page that will give the user a way to contact the current administrators of the website:

<img src="docs/contactUsPageM2.png">

The dedicated accessibility map allows users to search directly for a accessibility feature and add a review. By selecting a location icon on the map, a sidebar will appear, providing the necessary guidance to interact with the review component.

<img src="docs/uhm-rma-mapExample.png">

This is an example of what the add Review form will look like:

<img src="docs/uhm-rma-addReviewExample.png">

You can also browse all your reviews:

<img src="docs/listReviews.png">

<h3>Adding Suggestions</h3>

You can suggest a new accessibility feature, and it can be reviewed by an admin:

<img src="docs/AddSuggestionPageExample.png">

<hr>

<h1 align="center">Community Feedback</h1>

User feedback is gladly appreciated! You can fill out a survey linked below for any comments or suggestions and general performance questions. Furthermore, our contact page on the application itself has an email address if you want to contact us directly. 
[Rate My Accessibility Survey](https://forms.gle/L2ZAySJ9PkaoMnmc7) 

<hr>
<h1 align="center">Developer Guide</h1>
Developers can run the application locally following these steps: 

First, install [npm](https://www.npmjs.com/) to download and install the needed Javascript code packages and dependencies. 

```js
$ npm install
```

Second, create a .env file, which should contain:

```js
# Environment variables declared in this file are NOT automatically loaded by Prisma.
# Please add `import "dotenv/config";` to your `prisma.config.ts` file, or use the Prisma CLI with Bun
# to load environment variables from .env files: https://pris.ly/prisma-config-env-vars.

# Prisma supports the native connection string format for PostgreSQL, MySQL, SQLite, SQL Server, MongoDB and CockroachDB.
# See the documentation for all the connection string options: https://pris.ly/d/connection-strings

DATABASE_URL="postgresql://postgres:[password]@localhost:5432/[db_name]?schema=public"

# Auth Secret
AUTH_SECRET=Xmtn263YTsiFyQufW7V5YmfYGa3pZMsc
AUTH_URL=http://localhost:3000 # Base URL of your app

RESEND_API_KEY=re_h4G7LpAP_GB8PtuYJj29HWagQw8k1GJXM

RESEND_FROM="UHM RateMyAccess <noreply@uhm-rma.com>"
EMAIL_CODE_SECRET=d7f37324c208c9ab999b1312d6a72974bd695aa4d387565ce6a60426af5af6a5
APP_URL=http://localhost:3000

NEXT_PUBLIC_SUPABASE_URL=https://kwyekgebbvwdakzyfjau.supabase.co/
SUPABASE_SECRET_KEY=sb_secret_vCjQ6ayWlcaS7vS60fEY4w_3aJ-BYq6


DATABASE_URL="postgres://f58787db625c196318d6532ba575618b06da332624d370fa33ad42cda0dda918:sk_tlciOD0eh7omj1_weZekM@db.prisma.io:5432/postgres?sslmode=require"
DATABASE_URL_POOLED="postgres://f58787db625c196318d6532ba575618b06da332624d370fa33ad42cda0dda918:sk_tlciOD0eh7omj1_weZekM@pooled.db.prisma.io:5432/postgres?sslmode=require"
POSTGRES_URL="postgres://f58787db625c196318d6532ba575618b06da332624d370fa33ad42cda0dda918:sk_tlciOD0eh7omj1_weZekM@db.prisma.io:5432/postgres?sslmode=require"
PRISMA_DATABASE_URL="postgres://f58787db625c196318d6532ba575618b06da332624d370fa33ad42cda0dda918:sk_tlciOD0eh7omj1_weZekM@db.prisma.io:5432/postgres?sslmode=require"
```


<hr>
<h1 align="center">Development History</h1>
<hr>
<h1 align="center">Contact Us</h1>
<hr>
<h1 align="center">Milestones</h1>

[Milestone 1 Project Page](https://github.com/orgs/Rate-My-Accessibility/projects/1)

[Milestone 2 Project Page](https://github.com/orgs/Rate-My-Accessibility/projects/3/views/1)

[Milestone 3 Project Page](https://github.com/orgs/Rate-My-Accessibility/projects/5/views/1)

[![Rate My Accessibility CI](https://github.com/Rate-My-Accessibility/Rate-My-Accessibility-Application/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Rate-My-Accessibility/Rate-My-Accessibility-Application/actions/workflows/ci.yml)

<h1 align="center">Contact Us</h1>

Mace Mori (mmori6@hawaii.edu)

Donovan Tapper (tapperd@hawaii.edu)

Maximo Vicente (maximovi@hawaii.edu) 

Ian Kubo (iank9@hawaii.edu)

Nathan Leung (nathankl@hawaii.edu) 

