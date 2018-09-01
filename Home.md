Welcome to the Templates_dev wiki!

So basicity I'm going to use this wiki page to help me in my creative process.
This means @first it's going to be messy until I get it up and rolling.
So lets engage 


***

## GENERAL IDEA / CONCEPT
1. to have a website that displays my demo's and code samples
2. to have a website that displays my resources  
  -- Like create a fallback / bookmark page
3. which to choose ?  
  -- A landing page with sections?  
  -- A Multi page design per section?  
  ==> We going to use both:  
4. Using both how?
  -- landing page to display the different sections, for quick selection  
  -- For more in depth and extension a multi-page per section 
5. the pro & cons of our choice.  
  -- pro:  
  -- -- clarity each page dedicate to a specific chapter thus code is spread over multi-pages  
  -- con:  
  -- -- repeat of code -> must create a base template layout html page to copy from


## ROUGH MOCK-UP / LAYOUT DESIGN
1. header:  
  -- navigation bar: (nav-bar) [Band-logo - brand-name - nav(top-right)]  
  -- navigation mobile: (nav-mobile) "I'm thinking more for tablets than smartphones"  
  -- -- hamburger (nav-mobile-btn-open)&(nav-mobile-btn-close) => top-left  
  -- -- Branding (iether logo or name, maybe both if they fit?)
  -- -- mobile menu (nav-mobile-menu) silde-in from the left  
  -- -- mobile menu items (nav-mobile-menu-items) slide in one by one also from the left
2. main:  
  -- sections  
  -- -- css flexbox model
  -- -- card or box model (repeated - flex-wrap)  
3. footer  
  -- css grid model  
  -- -- row 1 => 2x columns [Branding logo + name] - [gap] - [Social (border-left(solid 1px)]  
  -- -- row 2 => 1x column (center) [&copy; copywright]

## DESIGN PRINCIPLES / CHOICES  
1. Html: -html5
2. Sass:  
 -- We are going to use sloppy sass => .scss  
 -- We are going to use the [7-1 pattern](https://sass-guidelin.es/#architecture)  
 -- We're also going to use the sass-naming-convention [lowercase hyphen-delimited](https://sass-guidelin.es/#naming-conventions)
3. Js  
 -- We are going to use jQuery

## GIT RULES
1. Master branch is for Milestone releases
2. Dev branch is the main clone repo branch where pull requests go
3. Feature branch is for the different milestones 
4. Fix is for an error to the Dev repo
5. HotFix is for an error to the Master repo

So to the very nice github people out there:  
-- use the issue tracker to log your work. Use the labels [issues, feature, milestone]  
-- clone the dev branch  
  --> use `$git checkout <existing branch>`to switch from dev to ...  
  --> use `$git checkout -b <new branch>`to switch from dev to ...
  --> then create a pull request via github and I'll pull it in check it out and merge the branch into dev

