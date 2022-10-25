### Install Extensions for [VSCode](https://code.visualstudio.com/)
Install the following [VSCode](https://code.visualstudio.com/) extensions:
- [Extension Pack for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack), which will automatically install for you the following extensions:
  - Language Support for Java™ by Red Hat
  - Debugger for Java
  - Test Runner for Java
  - Maven for Java
  - Project Manager for Java
  - Visual Studio IntelliCode
- [Optional]: [Gradle for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-gradle)
  - this extension will allow you to issue gradle commands using a GUI, instead of issuing them from the command line

![VSCode: Install 'Extension Pack for Java'](https://user-images.githubusercontent.com/14240889/197674694-3edbe7fe-02f5-48b4-851c-80dd2e59ce8a.gif)

Your VSCode should have at least the following Java-related extensions installed:

![VSCode: Installed 'Extension Pack for Java'](https://user-images.githubusercontent.com/14240889/197674870-de9ea87c-ed86-4656-a3b6-421c569df009.png)

---

### Run applications
To run the `main` method from `GeneBankCreateBTree.java` follow the steps in the gif below:
![VSCode: Run GeneBankCreateBTree](https://user-images.githubusercontent.com/14240889/197675092-7fefbad1-cf34-489b-8567-d5edf55df8b2.gif)

![VSCode: Run GeneBankCreateBTree Annotated](https://user-images.githubusercontent.com/14240889/197675412-68593acf-5ded-438d-9506-6356c2bbc767.png)

Similarly, you can run the `main` methods in:
- `GeneBankSearchBTree.java` and 
- `GeneBankSearchDatabase.java`

---

### Run jUnit tests
There are multiple ways to run jUnit tests, as shown in the gifs below:

#### From the `Testing` view:
![VSCode: Run jUnit Tests from Testing View](https://user-images.githubusercontent.com/14240889/197675607-20a85faf-adf5-41f7-a176-52c70d8baea2.gif)


#### From the `Explorer -> Java Projects` view:
![VSCode: Run jUnit Test from Explorer View](https://user-images.githubusercontent.com/14240889/197675610-77bad60a-6dd6-4118-835b-f26f0cffee9d.gif)


It is expected that some tests will fail, since the functionality they test is not yet implemented.
![VSCode: Run jUnit Tests (It is expected that some tests will fail)](https://user-images.githubusercontent.com/14240889/197675744-11c40107-af6f-4d90-99ea-ca06c4220685.png)

---

### Avoid committing changes to Eclipse configuration files
The following configuration files were originally created to ensure that a student is able to successfully open this project in [Eclipse](../../wiki/Instructions-to-run-in-Eclipse):
- `.classpath`
- `.project`
- `.settings/org.eclipse.buildship.core.prefs`

However, VSCode makes changes to these files. Avoid committing and pushing these changes to your repository, otherwise your team members may have issues running the project after pulling these files on their machines.

![VSCode: Do Not Commit Configuration Files](https://user-images.githubusercontent.com/14240889/197676178-a52f0cc6-f417-4d54-8fe1-9c361a13b18a.png)

#### Can we delete the Eclipse configuration files if none of us are using Eclipse?
Yes. If nobody in your team is using Eclipse, then feel free to:
- completely delete these configuration files
- add these files to `.gitignore` (so they will not be tracked in the future), as shown in the image below
- commit the deleted files and the changes to `.gitignore`, and
- push the commit to your repository

As a side note, IntelliJ IDEA does not require these Eclipse files, so these are safe to delete.
![VSCode: Ignore Eclipse Configuration Files](https://user-images.githubusercontent.com/14240889/197676695-d5ef374e-b5a5-44bb-8fc7-6b09ad23d7bc.png)
