# Set up VSCode for Salesforce

## Step 1: Create Project
open palette and enter 'SFDX: Create Project with Manifest'  
use standard template  
enter name for project  
select location for project

## Step 2: Connect to Org
open palette and enter 'SFDX: Authorize an Org'  
choose 'custom' to enter the url of the sandbox  
provide alias  
log in and allow access  

## Step 3: Retrieve data
open folder 'manifest'  
open package.xml
add section to retrieve customobjects type block with <name>customobject</name>
right click 'package.xml' and select 'SFDX: Retrieve Source in Manifest from Org'  
