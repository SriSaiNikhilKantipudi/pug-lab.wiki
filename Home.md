                                                    LAB 10

Deploying an Application on Heroku

Heroku is a cloud platform that build, monitor and scale applications.

Heroku provides services for developing and deploying the applications.
URL: https://lab10-ase.herokuapp.com

Steps Involved in hosting an application to Heroku:
1.Go to Heroku and create an account where we can login with our credentials.
- create a new app.
	- created an app named lab10-ase.
2. Now connect to Git Hub and connect your repository to the app created




![](https://github.com/SriSaiNikhilKantipudi/pug-lab/blob/master/e.PNG)

3. update the package.json file with node and npm versions.

"engines":

{
  "node": "12.9.1",
  "npm": "6.10.2"
}

4. Write a new text file named Procfile where you need to start your index.js file.

web: node index.js

5. Now install cli and login to Heroku using command prompt using

- heroku login

![](https://github.com/SriSaiNikhilKantipudi/pug-lab/blob/master/a.PNG)

6. Now reinitialize the existing repository name pug-lab using the git init command

- git init


![](https://github.com/SriSaiNikhilKantipudi/pug-lab/blob/master/f.PNG)

7. Now add the changes that you made to your git repository using add command

- git add .


![](https://github.com/SriSaiNikhilKantipudi/pug-lab/blob/master/b.PNG)

8. We need to commit the changes to the git repository so commit command is used.

- git commit -m ‘some message about the change’.

9. We need to push to the app we created in the heroku using push command

- git push heroku master


![](https://github.com/SriSaiNikhilKantipudi/pug-lab/blob/master/c.PNG)

Now a URL is generated so that we can access our application using the URL.

![](https://github.com/SriSaiNikhilKantipudi/pug-lab/blob/master/d.PNG)

-> https://lab10-ase.herokuapp.com

The output can be


![](https://github.com/SriSaiNikhilKantipudi/pug-lab/blob/master/11.png)




