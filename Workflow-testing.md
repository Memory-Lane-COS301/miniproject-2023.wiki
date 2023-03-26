# Testing in GitHub
Any tests you want done on code should be automatically run anytime you commit or pull any of your code.
The results for these test will be shown in the actions tab of our GitHub main page.
If a test fails you are able to see the specific reason for the fail by clicking test and seeing the errors that resulted.
Next to the Test there will be a red cross. When the red cross is clicked it will show a "Details" link. If this link is clicked it will take you to the workflow page where you can navigate to the step that failed (This step will be a dropdown section with a big red cross). Here you can see what failed and why it failed.
## Linter
When pushing, pulling or merging with either Dev or main your code will have to pass the linter test.
The linter will check the syntax and standard of your code (doesn't check if the code breaks anything).\
**It will fail for not having an empty line at the end or whitespaces at the end of the line**\
When committing to 'dev' there are files implemented which will automatically perform 'Prettier' on your code, which will remove any of the above issues.\
However when pulling into dev these files won't be implemented and your code may fail due to the above issues. Therefore you will need to run prettier on your code before opening the pull request.
