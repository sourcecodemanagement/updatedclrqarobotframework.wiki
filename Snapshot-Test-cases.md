*** Settings ***
Suite Setup
Suite Teardown
Library           Selenium2Library
Library           XML
Library           DateTime
Resource          ../../conf/resources/ComC/Atomic.txt
Resource          ../../conf/resources/ComC/Checklist.txt
Resource          ../../conf/resources/ComC/ExcelDataSetup.txt
Resource          ../../conf/resources/ComC/GeneralVerifications.txt
Library           AutoItLibrary
Resource          ../../conf/resources/ComC/Snap.txt
Resource          ../../conf/resources/ComC/Workflow.txt

*** Test Cases ***
TC001_CR35_FvP_BMO Corporate MasterCard Product_MasterCard Diners Club -CDN & USD
    CreateTestDataScalar    ${TEST_NAME}
    Launch Application
    Login as CAM
    Search for Customer from Footer    ${Customer_Tracking_ID}
    Navigate to Deals tab
    Click on the latest FR in Deals tab
    Click on Finance Transaction No. of the specific Product    BMO Corporate MasterCard
    Navigate to Funds tab
    Click Edit Button
    @{MCBC_NonFunding_Fee_List}    Get List of Non-Funding Fee Names
    @{MCBC_MCDC_Expected_NonFunding_List}    Get Expected List of Fee Names
    Verify Fee Names are displayed as expected    ${MCBC_NonFunding_Fee_List}    ${MCBC_MCDC_Expected_NonFunding_List}
    Select Non-Funding Fee    ${MCBC_NonFunding_Fee_List[0]}
    Click Save Button
    Navigate to App Details tab from Funds tab
    Click on Finance Transaction No. of the specific Product    MasterCard Diners Club (CDN & USD)
    Navigate to Funds tab
    Click Edit Button
    @{MCDC_NonFunding_Fee_List}    Get List of Non-Funding Fee Names
    Verify Fee Names are displayed as expected    ${MCDC_NonFunding_Fee_List}    ${MCBC_MCDC_Expected_NonFunding_List}
    Select Non-Funding Fee    ${MCDC_NonFunding_Fee_List[0]}
    Click Save Button

TC001_Customer Information_Application Information_section of the snapshot A_Customer
    [Setup]    Setup
    #Loading Page name list
    CurrentInfo
    #Loading Test Data
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #Launch Application and Login with Normal User
    Runkeywords    Launch Application
    ...    AND    Sleep    3
    ...    AND    Login as CAM
    Search Request No
    Comment    Navigate to Workflow Tab
    Navigate to Workflow Tab - Uncheck Active Checkbox - Refresh
    storing date
    Search Request No
    Navigating till Snapshot
    Clicking in Snapshot page and comparing values

TC002_Application Information_Relationship Information section of the snapshot A
    [Setup]    Setup
    #Loading Test Data
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #Loading Page name list
    CurrentInfo
    CurrentInfo_NoFields
    #Launch Application and Login with Normal User
    Runkeywords    Launch Application
    ...    AND    Sleep    3
    ...    AND    Login as CAM
    Comment    Search Request No
    Comment    Navigate to Workflow Tab - Uncheck Active Checkbox - Refresh
    Comment    storing date
    Comment    Search Request No
    Comment    Navigating till Snapshot
    Comment    Clicking in Snapshot page and comparing values
    Comment    Navigating to Funds Tab
    Comment    Navigating to Loan details page
    \    Navigating to Security Analysis Tab
    [Teardown]

sample
    CurrentInfo

TC024_Snapshot A_Snapshot B_Actual Customer Rate_ Standalone_Fixed Rate_Modified transaction_Keep Current Customer Rate (only for non-maturing loans) field = unchecked
    [Setup]    Setup
    #Loading Page name list
    CurrentInfo
    #Loading Test Data
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #Launch Application and Login with Normal User
    Runkeywords    Launch Application
    ...    AND    Sleep    3
    ...    AND    Login as CAM
    Search Request No
    Comment    Navigate to Workflow Tab
    Navigate to Workflow Tab - Uncheck Active Checkbox - Refresh
    storing date
    Search Request No
    Navigating till Snapshot
    Clicking in Snapshot page and comparing values for Actual Customer Rate_Snapshot A
    #Comparing values in Snapshot B
    Search Request No
    Navigate to Workflow Tab - Uncheck Active Checkbox - Refresh
    storing date
    Search Request No
    SnapshotB_Navigation
    Clicking in Snapshot page and comparing values for Actual Customer Rate_Snapshot B
    #Navigating to loan details tab

TC022_Pricing CR_Snapshot A_Snapshot B
    [Setup]    Setup
    #Loading Page name list
    CurrentInfo
    #Loading Test Data
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #Launch Application and Login with Normal User
    Runkeywords    Launch Application
    ...    AND    Sleep    3
    ...    AND    Login as CAM
    Search Request No
    Comment    Navigate to Workflow Tab
    Navigate to Workflow Tab - Uncheck Active Checkbox - Refresh
    storing date
    Search Request No
    Navigating till Snapshot
    Clicking in Snapshot page and comparing values for Actual Customer Rate_Snapshot A
    #Comparing values in Snapshot B
    Search Request No
    Navigate to Workflow Tab - Uncheck Active Checkbox - Refresh
    storing date
    Search Request No
    SnapshotB_Navigation
    Clicking in Snapshot page and comparing values for Actual Customer Rate_Snapshot B
    #Navigating to loan details tab

TC006_Customer Information_Application Information_section of the snapshot B
    [Setup]    Setup
    #Loading Page name list
    CurrentInfo
    #Loading Test Data
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #Launch Application and Login with Normal User
    Runkeywords    Launch Application
    ...    AND    Sleep    3
    ...    AND    Login as CAM
    Search Request No
    Comment    Navigate to Workflow Tab
    Navigate to Workflow Tab - Uncheck Active Checkbox - Refresh
    storing date
    Search Request No
    Navigating till Snapshot
    Clicking in Snapshot page and comparing values

TC001_Customer Information_Application Information_section of the snapshot A_Analysis
    [Setup]    Setup
    #Loading Page name list
    CurrentInfo
    #Loading Test Data
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #Launch Application and Login with Normal User
    Runkeywords    Launch Application
    ...    AND    Sleep    3
    ...    AND    Login as CAM
    Search Request No
    Comment
    Navigate to Workflow Tab - Uncheck Active Checkbox - Refresh
    storing date
    Search Request No
    Comment    Navigate to Workflow Tab
    Navigating till Snapshot
    Clicking in Snapshot page and comparing values with Analysis Tab

TC005_Exposure Information section of the snapshot A
    #Loading Page name list
    CurrentInfo
    #Loading Test Data
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #Launch Application and Login with Normal User
    Runkeywords    Launch Application
    ...    AND    Sleep    3
    ...    AND    Login as CAM
    Search Request No
    Comment    Navigate to Workflow Tab
    Navigate to Workflow Tab - Uncheck Active Checkbox - Refresh
    storing date
    Search Request No
    Navigating till Snapshot
    Clicking in Snapshot page and comparing values_Exposure page
