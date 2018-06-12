## Roadmap Overview 
---------------------


| Icon          | Description   |
| ------------- | ------------- |
| Completed     | Check mark    |
| Not Started   | No check      |
| In progress   | :hammer:      |
| blocked       | :key:         |
| Stretch goal  | :tophat:      |

## Try .NET Roadmap 2018 
----------------------------

In 2017 we did a limited preview of Try .NET on docs.microsoft.com. Try .NET is a an inline code runner the scratchpad that enables people to experiment and learn .NET Core in the browser. 

*Note: Currently, Try.NET only supports C# but, we plan to support F# and VB in the near future.*

As we explore the next iteration of the service, we have created a set of themes that will work towards to provide value to our users. 

# Try .NET Themes 

- **Friction-free Exploration**: Try .NET  was created to enable users to test and explore .NET core in the browser.   In September 2017, we launched the first login-free Try .NET experience across docs.microsoft.com including [quick starts](https://docs.microsoft.com/en-us/dotnet/csharp/quick-starts/) and [reference documentation](https://docs.microsoft.com/en-us/dotnet/api/system.datetime?view=netcore-2.1). Over the course of the year, we will continue to expand these experiences across docs and 3rd party documentation.
- **Simple to Embed**: As we grow our customer and user base, we want to enable seamless end to end experiences. It is not only essential for us to create friction-free user experiences but, to allow all .NET content developers to embed Try .NET easily to their documentation, blogs or websites. 
- **Smooth transition (*Save and work locally*)**: Getting started, exploring and testing with Try .NET is excellent. As a service, we want to enable our users to save their work to smoothly to a repo or storage of your choice or easily open up their code in an editor(E.g. Code or VS).

# Friction-free Exploration 

From the begin(September 2017), we have worked to create easy ways for developers to explore and test .NET code in the browser.  For example, over the past six months, we have focused on supporting multiple console applications(*see image A and B*).  

![image A](https://user-images.githubusercontent.com/2546640/31156287-a357ca5e-a881-11e7-88b9-100d09712a40.gif)
*Image A*
![image B](https://user-images.githubusercontent.com/2546640/31154776-60fc3820-a877-11e7-9330-ba7cdaa7e639.gif)
*Image B*

We still have a so much more we are eager to get done. Our community has asked for more  .NET Core app support.  As Try .NET expands to support more .NET Core applications, you will see a significant focus on the basic developer expectations. 

## Basics 

Users do expect some basic attributes, with their online developer experiences. The goals of these features are to make the transition to a local editor as comfortable as possible.

- [x] IntelliSense.
- :hammer: GitHub Integration.
    - [x] Gist Support
    - [ ] Load .NET Core project repo
- [x] Set Custom themes.
- [x] Use predefined VS Code themes. 
- :hammer: Support for .NET Core applications.
    - [x] Console Application.
    - :hammer: ASP.NET Core application.
- [ ] Multiple language support.
- :hammer: Cross browser support.
- [ ] Support for 3rd party libraries.
- [ ] Mobile Support - Try .NET working on mobile.

# Simple to Embed 
We built Try .NET to enable great experiences for users to easily engage with .NET code in the browser. As we grow, we want to allow content developers to embed Try .NET content on to their sites easily. 
- :hammer: Create a sign up proceess 
- [ ] Try .NET API
- [x] Just an **iframe**: Just an iframe: iframes are heart the acquisition process. You can see our current embed story here. Over the course of this year, it is our goal to continue to simplify and improve our embed story.
- [ ] Try .NET documenation: We are committed to creating proper developer documentation.  It is essential that our developers have the support they need to get up and running with our services quickly.

# Smooth Transition(*save and work locally*)