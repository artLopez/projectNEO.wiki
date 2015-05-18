<p>We used Travis CI to facilitate our continuous integration development practice and for automated phpunit testing. Team members could work on their local machines and push code to the GitHub repository as often as they wished. GitHub would trigger Travis Ci after every commit, once Travis CI finished it would send out email notifications to each member of the team. <br /><br />
Below is a list and brief description of configurations and pacjages required by Travis CI to work properly.<br/>

<ul>
  <li>Composer</li>
  <p>an application-level package manager for the PHP programming language that provides a standard format for managing dependencies of PHP software and required libraries.<br/>Composer reads composer.json for configuration instructions, this file contains information about the project, authors, where the main files are located, and required dependencies.</p>

  <li>phpunit</li>
  <p>a unit testing framework for the PHP programming language.</p>
  <li>.travis.yml file</p>
  <p>Travis CI looks for this file in the root of the repository and it is used as instructions for how the build should be executed. There are four "required" commands in this file and an optional one, these are discussed below.
<ul>
 <li>language</li>
 <p>This is where you specify the language of your project, Travis CI support most of the popular languages. <a href="http://docs.travis-ci.com/user/getting-started">click here for a list of supported languages.</a></p>
 <li>php</li>
 <p>Here you specify the versions of your language in which you would like to test. We asked Travis to test our code versus php: 5.4, 5.5, and 5.6</p>
 <li>before-install</li>
 <p>In this section you instruct Travis CI to install any dependencies required before any scripts are run. for example we used composer to manage dependencies, so we tell Travis to install or update before the script is executed. We did not need to ask that phpunit be installed because Travis CI automatically dies this for the php language.</p>
 <li>script</li>
 <p>In this section you specify any scripts you wish to run against your project. The script we ran was phpunit this triggers unit testing. Phpunit reads phpunit.xml for the configuration of the test.</p>
<li>notification</li>
 <p>This command is not required, but it helps everyone in the team know whether the current version on the repository is working. To configure this command you write the emails of any team member who needs to be notified under the "recipient" command. There are two more commands for notifications "on_success" and "on_failure", there are three self explanatory options here always, change, and never.</p>
</ul>

</P>
</ul>  
</P>
<br/>
<h2>Screenshots</h2>
<br/>
![travis](https://github.com/artLopez/projectNEO/blob/master/images/travis.png)
<br/>
![travis](https://github.com/artLopez/projectNEO/blob/master/images/travis_execution.png)
<br/>
![travis configuration file](https://github.com/artLopez/projectNEO/blob/master/images/travis_yml.png)
<br/>
![phpunit](https://github.com/artLopez/projectNEO/blob/master/images/phpunit.png)
<br/>
![composer](https://github.com/artLopez/projectNEO/blob/master/images/composer.png)