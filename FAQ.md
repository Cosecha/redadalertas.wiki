# Frequently Asked Questions

### Why Open Source?

Many people wonder why something so sensitive and possibly controversial would be developed so openly. After all, doesn't this expose this to people being hacked?

**First**, open-source software increases the quality of the codebase, and can be more secure.

Let's say this project was privately developed, and we currently have 1 developer working on the project ([Me](http://celsomireles.com)). In essence, the thousands of people who would be using this tool would be placing all their trust in my technical abilities to make something secure.

That's a lot of pressure, and I'm not that good. :-)

I would never recommend people put that much trust in me. However, with an open-source project. The code created is open for other experts to audit, critique, and point out vulnerabilities.

With open-source software, instead of having to trust a few unknown developers, you are trusting a community of developers that are monitoring, auditing, finding issues, and helping fix them.

This is the power of open-source software.

### What if people report fake raids to scare people?

The way the system is designed, this will minimized.

Check back soon for details.

### I'm not a coder, how can I help?

Thanks for wanting to help! Check out the page for non-coders, and decide how you want to contribute?

### I'm a developer, how can I help?

Awesome! Let me know my [submitting an issue](https://github.com/Cosecha/redadalertas/issues) on this repo, or commenting on an issue you want to work on.

### Do you accept donations?

We will need money to pay for hosting and online infrastructure.

But money is tricky, and we want to be transparent. So for right now, I'm covering the costs of the domain and any servers for staging and testing.

Check back soon to see if we have a way to donate later?

### Will you charge for this?

No. There is no monetization strategy for this. And we don't plan on running ads, since they track a lot of information.

We will have to run on donations and volunteer time. More thinking needs to be done on how to make this sustainable.

### What about other languages?

The default language for this app is currently designated to be Spanish, with the option to select English. This is because the majority of undocumented people speak Spanish.

This does not mean we can forget about undocumented immigrants who speak other languages. That's why we will be designing with internationalization in mind, and we will depend on volunteers to provided translations for the UI and alerts.

If you would like to volunteer as a translator, let us know by [creating an issue](https://github.com/Cosecha/redadalertas/issues) in the repository.

### How will the raid verification process work?

For this system to work, 2 groups of people will need to participate in the app.

1. People who subscribe to an app
1. People who report and verify raids

People in group 1 will only have to subscribe to SMS alerts. This means we only have to collect a phone number and zip code from them, and they will not have to provide other details. Their interaction with the web app ends here, unless they decide to be able to report and verify raids, which will convert them to a Group 2 type user.

People in group 2 are the ones that will report and verify raids. They will need to authenticate with Facebook and provide more personally identifiable information.

#### Reporting a raid

To report a raid, a user in group 2 needs to report it, AND a certain number of other users need to verify the raid. Ideally, at least one Group 2 user identified as a lawyer will have to verify.

Once a raid is verified, an SMS alert will be triggered to the people in Group 1 that are nearby that raid. Area code and zip code data will be used to determine this.

We are also considering using a rating system to assign more credibility to people that report and verify accurately. So with time, this system will get stronger.

### What prevents anti-immigrants/evil pranksters from joining the app and sending out fake alerts just to terrorize people?

As explained in the question above, raids will only be triggered until a critical mass and/or people with enough credibility have verified a raid.

### Who will be the ultimate arbiter of what is or is not a rumor/hoax?

There will not be a person to be the 'ultimate arbiter'. There will be an algorithm that will perform this. That algorithm will be improved with time.

In the case that manual changes to the database are needed to disable accounts that the algorithm failed at containing, one of the core developers will do so manually.

It is important to note, that this system is being designed to not need 'staff' maintaining this. This is mainly because there is currently no staff. No paid work has gone into this project, as of right now.

### How will the verified report reach the local communities impacted by the sweeps/raids?

The plan for the Miminum Viable Product (MVP) is to have the alerts delivered by SMS. In later iterations, we may do so by push notifications delivered through a mobile app.

### Who will send “verified” alerts to those who have signed up to the service?  Will this be an automatic process or human-managed/vetted/supervised?

The alerts will be triggered by an algorithm server-side. It will not be human triggered. See above for the the specifics on how that algorithm will work.

### If let’s say a targeted sweep is verified at a home in Porterville, CA, what will be the purpose of verifying everyone on the list serve if such an action has already passed?

Alerts will only be sent to those deemed to be in the vicinity of the raid. We will have different types of raids reported:
- Home Raid
- Work Raid
- Traffic Checkpoint

Only work raids and traffic checkpoints will be sent as alerts to people nearby. This is because there is little value in sending info about a home raid nearby, and serves more to spread fear.

### Will the app connect impacted folks with local services and assistance?

This is not within the scope of the app at this moment. However, if enough organizational support is present and requesting this, we may add this to later iterations of the project.
