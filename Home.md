Thanks for your interest in this project. I'll use this wiki to explain a bit about the extension, why it was build and how it works.

Our company uses Jenkins as a CI server to build/test/deploy all our .NET code, which works great, but I was missing an easy way to trigger builds manually. There is an excellent API available which I started to explore. A Visual Studio extension was an easy and obvious choice, so there it was... the Jenkins Manager (worst name ever, I know).

Requirements:
* Jenkins server (min v1.367)
* Visual Studio 2013 ([other versions planned](https://github.com/tomkuijsten/vsjenkinsmanager/issues/35))

Screenshot:

<img src="https://github.com/tomkuijsten/vsjenkinsmanager/blob/master/Resources/Wiki/VS-JenkinsPlugin-LinkToCurrentSolution.png" style="float: right">

Quick howto:
* [Install the extension](https://visualstudiogallery.msdn.microsoft.com/3471d451-c1f1-4273-b305-acf81e4f8b32)
* [Add a server](https://github.com/tomkuijsten/vsjenkinsmanager/wiki/Add-a-server)
* [Create a shortcut](https://github.com/tomkuijsten/vsjenkinsmanager/wiki/Create-shortcut)
