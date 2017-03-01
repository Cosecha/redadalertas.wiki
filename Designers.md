# Design

Welcome Designers! This page will hopefully provide a clear vision of the app.

## Branding Guidelines

**NOTE:** This document is intended to be a living document. Nothing here is set in stone, and can be changed. Consider these more like *guidelines*.

![Guidelines](https://pbs.twimg.com/media/C5zz74pWUAA9-gC.jpg)

### Color

We have no official color scheme. I literally chose it because some designers at work called it 'Focus Group Blue', in reference to the fact that this color seems to outperform others in design focus groups.

Feel free to suggest a color scheme.

### Design Style

To make things simple, I suggest striving for a minimalist, clean design style. Let's try to follow the [Material Design](https://material.io/guidelines/material-design/introduction.html) principles.

---
## User Flow

Some idea of what the user flow would probably be helpful at this point.

Here is a description of the pages.

#### Home
|        Home Page                                      |
|-------------------------------------------------------|
|        Generic Landing Page Text                      |
| **Button**: [Sign In] Takes people a a [sign in](#SignIn) page.  |
| **Button**: [Sign Up] Takes people to a [sign up](#SignUp) page. |
|  *Link*: to change language                           |

#### SignIn
|       Sign In Page (Verifiers)                                    |
|-------------------------------------------------------|
| This page will have a form with two fields and a submit button |
| [Phone Number] |
| [Password]     |
| **Button**: [Sign In] |

#### SignUp (Subscribers)

|       Sign Up Page (Subscribers)                                   |
|-------------------------------------------------------|
| This page will have a form with two fields and a submit button |
| [Phone Number] |
| [Zip Code]     |
| **Button**: [Sign Up] |

#### Mobile Confirmation
|    Mobile Confirmation Page                                 |
|-------------------------------------------------------|
| This page will have a form with one field  |
| [Confirmation Code] |
| **Button**: [Confirm] |
| Submitting will take to a Success Page

#### SignUp (Verifiers)
|    Sign Up for Verifiers                                 |
|-------------------------------------------------------|
| Will just have a 'Sign Up with Facebook' button  |
| **Button**:[Sign Up with Facebook]  |
| Submitting will take to the [Dashboard](#Dashboard) |

#### Dashboard
| Dashboard Page    |
|---------------------------------------|
| This page will have a feed of alerts that need to be verified |
| Clicking on one raid, will take you to a page displaying info on that specific raid |

#### Raid Details
| Raid Page Include |
|---------------------------------|
| - Date/Time reported |
| - Location   |
| - Description |
| - Type ['work', 'home', 'checkpoint'] |
| - Media (photos, video?) |
| - Verified Status |
| **Button** [Verify] Should take you to another page to verify |
