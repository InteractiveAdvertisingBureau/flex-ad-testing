# IAB Flex Ad Testing

This project supplies samples and test helpers for the coming Flexible Ad formats.
It is broadly broken into two areas: code you might use as a publisher on your site **(src)** 
and sample code that shows some of the IAB test ads hosting within a flex container on
sample pages **(samples)**


## Project Structure ##

The below table highlights the main files of interest. There may be more files in a given directory that
are for testing or explanation.


| Directory or File          		| Description                                                                                 |
| --------------------------------- | ------------------------------------------------------------------------------------------- |
| **src**                     		| Top directory holding SDK and styles                                                        |
| pub-flex-styles.css         		| CSS classes to define a flex container with current aspect ratios (2017).                   |
| slot_definition_techniques.html 	| Description of a variety of techniques to define flex unit containers on the publisher page |
| **src/js**                		| Fles Ad Testing Javascript code |
| iab-flex-ad-tester.js    			| Flex Ad Testing SDK file. Include this on your publisher pages to test or inject flex ad units |
| **src/images**              		| Minimal images that can be used for defining flex containers. This technique has been eclipsed by the _padding-top_ technique for defining flex containers |
| **samples**                 		| Top directory holding sample publisher pages and embedded ads for testing                   |
| three_column.html   				| Sample three column layout with sample flex ads inserted |
| twin_sidebars.html   				| Sample layout with twin sidebars and sample flex ads inserted |
| **samples/dfp**   				| Sample ads served from Google DFP (Doubleclick for publishers) |



## Defining Flex Containers with CSS and Markup ##

The IAB has developed and provided CSS styles and a recommended markup structure for flex ad containers.
The provided structure and technique maximizes performance and compatibility by relying on CSS and simple markup
instead of Javascript and manually measuring aspect ratios. You can read more about this in the file
[slot_definition_techniques](./src/slot_definition_techniques.html).
This code is offered under the MIT open source license.

Include the file **_pub-flex-styles.css_** or incorporate the style classes into your site's main CSS file.

Define the following markup (example is a 4x1 container). This establishes the container. 
Markup to anchor the ad being served from an ad server should be added at **AD INSERTED HERE** 
in the below sample

```
<link rel="stylesheet" href="//your-cdn.com/src/pub-flex-styles.css">
...
<div class="iab-flexad">
	<div class="iab-flexsizer flex-4x1" ></div>
	<div class="iab-adcontent">
		<!-- AD INSERTED HERE -->
	</div>
</div>
```


## Using the Flex Ad Testing SDK ##

The IAB Flex Ad Testing SDK allows publishers to easily insert flex ad units into their existing page
structure for the purposes of testing. This Javascript include does the (not so) heavy lifting of inserting
the needed flex container styles and markup and allowing the user to insert flex containers and ads into
their existing sit markup with minimal changes.

**Example: Including the Flex Ad Testing SDK**

```
<script src="http://flexads.iabtechlab.net:8080/src/js/iab-flex-ad-tester.js"></script>
<script>
	(function(){
		iab.flexAds.setup();
	})()
</script>
```

The above code will add the IAB Flex Ad Testing SDK menu to an existing page. This is a floating menu that helps by injecting
flex containers and ads into an existing page.

![Flex Ad Testing SDK Menu](./src/images/sdk_menu.png "Flex Ad Testing SDK Menu")


### To insert a DFP ad into a location ###

1. Enter a css selector to the _Target Selector_ box or click the _Toggle Element Selection_ button and click an element to target.
2. Select a value from the _Unit Size_ dropdown. This is the Flex container size that will be inserted at the desired element.
3. Enter your DFP Ad Id into the _DFP Slit Id_ text box.
4. Click _Insert DFP_ button.


### To insert Raw ad or Ad from another Ad Network ###

1. Enter a css selector to the _Target Selector_ box or click the _Toggle Element Selection_ button and click an element to target.
2. Select a value from the _Unit Size_ dropdown. This is the Flex container size that will be inserted at the desired element.
3. Select the **Markup** tab to display the two boxes for HTML Content and Script
4. Enter any markup into the _HTML Content_ text box.
5. Enter any script or script includes into the _Script_ text box.
6. Click _Insert Content_ button.

**Disclaimer**

THE STANDARDS, THE SPECIFICATIONS, THE MEASUREMENT GUIDELINES, AND ANY OTHER MATERIALS OR SERVICES PROVIDED TO OR USED BY YOU HEREUNDER (THE "PRODUCTS AND SERVICES") ARE PROVIDED "AS IS" AND "AS AVAILABLE," AND IAB TECHNOLOGY LABORATORY, INC. ("TECH LAB") MAKES NO WARRANTY WITH RESPECT TO THE SAME AND HEREBY DISCLAIMS ANY AND ALL EXPRESS, IMPLIED, OR STATUTORY WARRANTIES, INCLUDING, WITHOUT LIMITATION, ANY WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AVAILABILITY, ERROR-FREE OR UNINTERRUPTED OPERATION, AND ANY WARRANTIES ARISING FROM A COURSE OF DEALING, COURSE OF PERFORMANCE, OR USAGE OF TRADE. TO THE EXTENT THAT TECH LAB MAY NOT AS A MATTER OF APPLICABLE LAW DISCLAIM ANY IMPLIED WARRANTY, THE SCOPE AND DURATION OF SUCH WARRANTY WILL BE THE MINIMUM PERMITTED UNDER SUCH LAW. THE PRODUCTS AND SERVICES DO NOT CONSTITUTE BUSINESS OR LEGAL ADVICE. TECH LAB DOES NOT WARRANT THAT THE PRODUCTS AND SERVICES PROVIDED TO OR USED BY YOU HEREUNDER SHALL CAUSE YOU AND/OR YOUR PRODUCTS OR SERVICES TO BE IN COMPLIANCE WITH ANY APPLICABLE LAWS, REGULATIONS, OR SELF-REGULATORY FRAMEWORKS, AND YOU ARE SOLELY RESPONSIBLE FOR COMPLIANCE WITH THE SAME, INCLUDING, BUT NOT LIMITED TO, DATA PROTECTION LAWS, SUCH AS THE PERSONAL INFORMATION PROTECTION AND ELECTRONIC DOCUMENTS ACT (CANADA), THE DATA PROTECTION DIRECTIVE (EU), THE E-PRIVACY DIRECTIVE (EU), THE GENERAL DATA PROTECTION REGULATION (EU), AND THE E-PRIVACY REGULATION (EU) AS AND WHEN THEY BECOME EFFECTIVE
