This page aims to guide you in creating your first test using Idelium.

There will be three steps to follow:

1. Login to Idelium AS
1. Create a step
1. Create a test
1. Create a test cycle
1. Launch the test with idelium-cli
1. Check the test result

## Login to Idelium AS

To access Idelium AS, you need to use the following credentials:

Username: **demo@idelium.io**

Password: **demo**

![](https://idelium.io/assets/wikiimages/idelium_login.png)


## Import the demo Postman test

### Introduction

This file was created using the demo of postman client called "Postman Echo".

You can download the file directly from the following link:

https://github.com/idelium/idelium-api/blob/main/testfile/postman/Postman%20Echo.postman_collection.json

### Create a test

Here is the translation of your text into English:

"Go to the 'step' section, click on 'new step,' enter the name of the step, and click on 'add step.' 
Then, choose 'step type' as 'postman' and 'postman collection' from the dropdown menu. Drag the Postman file into the 'upload' section and click 'add.'

![Image](https://idelium.io/assets/wikiimages/postman_upload_file.png)

## Create a Test

Go to the 'test' section, click on 'new test,' and drag the 'step' to the right. Enter the mandatory name and description, and click 'create.'

![Image](https://idelium.io/assets/wikiimages/postman_create_test.png)"


## Create a test cycle

Navigate to the side menu and select "test cycles." Drag the "Idelium Test" into the "Selected Test" box. Fill in the required fields above and click on "create."

![](https://idelium.io/assets/wikiimages/postman_create_new_tc.png)

Now you are ready to launch the test.

## Launch the test with idelium-cli

### Prerequisites

Install idelium-cli (https://github.com/idelium/idelium-cli) on your PC.

Make sure a version of Chrome is installed on your PC.

### Downloading the API key from Idelium AS

To enable idelium-cli to communicate with Idelium AS, you need to download the API key. On the side menu, click on "API Key" and download the file. Rename it to ".idelium" and place it under your user's home directory.

### Run the command

`idelium --idCycle=1 --idProject=1 --environment=demo --ideliumwsBaseurl=https://localhost
``

Once it's finished, you are ready for the next step and can return to Idelium AS.

![](https://idelium.io/assets/wikiimages/postman_terminal_idelium_cl.png)


### Test results

To see the test results, go to the side menu and click on "Test Performed." There, you will find the name of the test cycle. Click on it to view the list of launched tests. By clicking on a test, you can see the outcome:

* Green - Test completed successfully.
* Red - Test failed.
* White - Test in progress.

![](https://idelium.io/assets/wikiimages/postman_test_result.png)

At this point, the following popup will appear and click on "Postman Collection Details": 

![](https://idelium.io/assets/wikiimages/postman_result_test2.png)

And then you arrived to the results of all call of this step:

![](https://idelium.io/assets/wikiimages/postman_result_test3.png)

