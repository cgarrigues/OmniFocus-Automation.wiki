# Initial Setup

To use this automation you will need to be using [OmniFocus](https://www.omnigroup.com/omnifocus/) version 3.8 or later. At this writing, 3.8 is available as a test build for either Mac or iOS.

I wrote it for use on the Mac, but I believe it should also work on iOS. If it doesn't, pull requests are accepted.

It also uses [Bear](https://bear.app) as a backing store for the templates. Bear was selected because it is available on both Mac and iOS and had a sufficiently rich [API](https://bear.app/faq/X-callback-url%20Scheme%20documentation) to do what I needed for this automation.

Once both applications are running on your system, you will need to 

1. Open the OmniFocus Automation Plugins window and drop `Process Inbox.omnijs` there.
1. Get the API Token from bear as documented on the [API](https://bear.app/faq/X-callback-url%20Scheme%20documentation) page and put it in `Process Inbox.omnijs` in the `bearToken` variable.
1. Create a few notes in Bear as follows:
   

```
# New Task
- «Title» @tags(«tags») @project(«project»)
#TaskPaper
```

and

```
# New Project
- «Title» @tags(«tags») @folder(«folder»)
#TaskPaper
```

1. Customize your toolbar in Omnifocus and drag `Process Inbox` to your toolbar.
1. Put something in your inbox and run the automation.

This gives you the bare minimum to get started, but it's not very interesting until you've provided your own templates. See [Sample Use Cases](samples)


