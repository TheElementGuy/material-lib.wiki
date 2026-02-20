First, you need to tell your code to use my code. Throughout this tutorial, you can take a look at an example mod: [TheElementGuy's More Metals and Ores](https://github.com/TheElementGuy/more-metals-1.21.X). Use the `tegmatlib` branch.

You should have a GitHub account.

To begin this process, you will need to create a GitHub personal access token (classic). If you've done this before, you might not need to do it again. Here are the steps:
1. Click on your profile picture
2. Click "Settings"
3. Click on "Developer Settings" (near the bottom)
4. Click on "Personal Access Tokens" -> "Tokens (classic)"
5. Create a new token
6. In the note, write "material-lib"
7. Select "read:packages"
8. Generate the token
9. If you are on Linux or MacOS, look up how to do this step. On Windows, go to C:\Users\yourusername and create a new folder: .gradle
10. In C:\Users\yourusername\\.gradle create a new file: gradle.properties
11. Write the following two lines (making the replacements, obviously):
<pre>gpr.user=YOUR_USERNAME
gpr.key=YOUR_KEY</pre>
12. Save it

That was intense...but now it's over!

The relevant file in TEG's MMO is build.gradle. Look for your `repositories` block. It should look something like this:
<pre>repositories {
    mavenLocal()
    maven {
        // location of the maven that hosts JEI files since January 2023
        name = "Jared's maven"
        url = "https://maven.blamejared.com/"
    }
}</pre>

Now add this to it:
<pre>maven {
    url = uri("https://maven.pkg.github.com/theelementguy/material-lib")
    credentials {
        username = project.findProperty("gpr.user") ?: System.getenv("GITHUB_ACTOR")
        password = project.findProperty("gpr.key") ?: System.getenv("GITHUB_TOKEN")
    }
}</pre>

You should have this at the end:
<pre>repositories {
    mavenLocal()
    maven {
        // location of the maven that hosts JEI files since January 2023
        name = "Jared's maven"
        url = "https://maven.blamejared.com/"
    }
    maven {
        url = uri("https://maven.pkg.github.com/theelementguy/material-lib")
        credentials {
            username = project.findProperty("gpr.user") ?: System.getenv("GITHUB_ACTOR")
            password = project.findProperty("gpr.key") ?: System.getenv("GITHUB_TOKEN")
        }
    }
}</pre>

Refresh Gradle, and you are done! It's time to move on to the next step: coding.