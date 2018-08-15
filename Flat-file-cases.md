*** Settings ***
Suite Setup
Suite Teardown    #SuiteTeardown
Library           Selenium2Library
Library           XML
Library           DateTime
Resource          ../../conf/resources/ComC/Atomic.txt
Resource          ../../conf/resources/ComC/Checklist.txt
Resource          ../../conf/resources/ComC/ExcelDataSetup.txt
Resource          ../../conf/resources/ComC/GeneralVerifications.txt
Resource          ../../conf/resources/ComC/Strata.txt
Library           OperatingSystem
Resource          ../../conf/resources/ComC/FlatFile.txt
Resource          ../../conf/resources/ComC/TextFileValidation.txt

*** Test Cases ***
sample
    Comment    @{list1}    create list    test1    test1
    Comment    @{list2}    create list    test1
    Comment    Should Contain    ${list1}    ${list2}
    Comment    : FOR    ${var}    IN    @{list}
    Comment    \    @{variable}    create list    123    123    3
    Comment    \    Set Suite Variable    ${variable}
    Comment    \    XML_Verify_NoOfDigits_Iteration    ${var}
    Comment    nvaigate
    Comment    Get List Items
    ${x}    Get File    C:\\Users\\rvasant\\Desktop\\Sample18.txt
    Comment    ${x}    Get File    C:\\Users\\rvasant\\Desktop\\Sampletext.txt
    ${y}    Get Line Count    ${x}

TC012_CS_APPLICATION_FEES
    ${file}    Get File    C:\\Users\\rvasant\\Desktop\\Sample18.txt
    Set Suite Variable    ${file}
    Verify Header and Verify Row count
    Duplicate Check
    Field Check
    Positionvalidation

Text Validation
    #Open text file
    Comment    Run Keywords    ${x}=    Get File    C:\\CLR QA\\CLR details.txt
    Comment    @{lines}=    Split to lines    ${x}
    Comment    : FOR    ${line}    IN    @{lines}
    Comment    \    log    ${line}    WARN
    ${var}=    Get File    C:\\Users\\skuma52\\Downloads\\Sample.txt
    Log    ${var}
    @{lines}=    Split to lines    ${var}
    ${listvariable}=    Set Variable    @{lines}
    log list    ${listvariable}
    ${new}=    Remove From List    ${listvariable}    1
    Log    ${new}
    @{list}    Split String To Characters    ${new}
    log list    ${list}
    #Deal Id Postion validation
    Log List    @{list}[3]
    Log List    @{list}[34]
    Comment    ${m}=    Get Length    @{list}[34]
    Comment    log    ${m}
    Run Keyword If    '@{list}[3]'!='{EMPTY}'    log    DealId value starts
    Comment    Run Keyword If    '@{list}[34]'=='{EMPTY}'    log    DealId ends
    Should Contain    @{list}[34]    ${SPACE}
    Comment    : FOR    ${item}    IN    @{lines}
    Comment    \    Remove String    \\t
    Comment    \    log    ${item}
    Comment    \    log list    @{lines}
    Comment    : FOR    ${item}    IN    @{lines}
    Comment    \    @{result}=    Slogplit String    \\n
    Comment    log list    @{result}
    Comment    appender    @{result}    @{lines}
    Comment    \    ${var}=    Get File    C:\\Users\\skuma52\\Downloads\\Sample.txt
    Comment    \    @{lines}=    Split to lines    ${var}
    Comment    Comment    \    @{y}=    Split String    @{lines}
    Comment    Comment    \    log list    ${lines}
    Comment    ${var1}=    Get File    C:\\Users\\skuma52\\Downloads\\Sample.txt
    Comment    ${var}    Set Variable    ${var1}
    Comment    @{list}    Split String To Characters    ${var}
    Comment    log list    ${list}
    Comment    ${var1}=    Get File    C:\\Users\\skuma52\\Downloads\\CS.APPLICATION_FEES.txt
    Comment    log    ${var1}
    Comment    ${var}    Set Variable    ${var1}
    Comment    @{list}    Split String    ${var}    ${SPACE}
    Comment    log list    ${list}
    Comment    : FOR    ${var}    IN    @{list}
    Comment    \    Run Keyword    List Should Not Contain Duplicates    ${list}
    Comment    ${EMPTY}

Samp1
    Setup Text file    ${textFileName}
    Verify Deal ID exists for all the records    ${file}    36    36
    Check Particular field    ${file}    3    34

Test1
    #Invoke Test case from Test data sheet
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #Open Text file
    Setup Text file    ${textFileName}
    ${linesCount}    Get Line Count    ${file}
    @{lines}    Split To Lines    ${file}
    #Open Mapping file and Fetch info for particular field
    GetMappingFileData    ${SheetName}    Borrower Tracking ID
    Run Keyword If    '${linesCount}'>'2'    Fetch Record info    ${file}    ${Start Position}    ${End Position}    ${len}
    ...    ${linesCount}

TC012_CS_APPLICATION_DAILY
    #Invoke Test case from Test data sheet
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #step1
    #Open Text file
    Setup Text file    C:\\sandy\\servicecredit_flatfileframework\\Test data for files\\FP\\SAMPLE.TXT
    ${linesCount}    Get Line Count    ${file}
    @{lines}    Split To Lines    ${file}
    Set Suite Variable    @{lines}
    #2. Verify Header
    Verifying Header record
    Comment    #Open Mapping file and Fetch info for particular field
    Comment    GetMappingFileData    ${SheetName}    Borrower Tracking ID
    Comment    Run Keyword If    '${linesCount}'>'2'    Fetch Record info    ${file}    ${Start Position}    ${End Position}
    ...    ${len}    ${linesCount}
    #3. Verifing duplicate records and duplicate unique fields
    Comment    Check duplicates records
    #Step4
    Comment    Verify record presented in extract file    ${Search_Finance_Request_No}
    #5. Verifiying fixed length file
    Comment    GetMappingFileData    ${SheetName}    Total Connected Commercial Applied for Amount
    Setup Mapping File    ${mappingFile}
    log    ${SheetName}
    Fetch last row data from Mapping sheet    ${SheetName}
    Comment    Verifying fixed length file    ${file}    ${End Position}    ${linesCount}
    #6. Verify sequence and number of columns in the extracted File.
    #7. Verify the start & end position of each field
    Comment    Verify the start and end position of each field    ${SheetName}    ${linesCount}
    #8. Verifying no of records
    Comment    Verify records count    ${linesCount}
    #9. Verification of Character fields
    Comment    Verification of Character fields    ${SheetName}    ${linesCount}
    #10. Verification of Numeric fields
    Verifying Number Properties    ${SheetName}    ${linesCount}
    #11. Verification of Date fields
    Comment    Verification of Date fields    ${SheetName}    ${linesCount}
    #12. Verify Trailer
    Comment    Verify Trailer record    ${linesCount}
    #13. Verify that there no records without Tracking No in the extract file
    Comment    Verify Borrower ID exists for all records    ${SheetName}    ${linesCount}    Borrower Tracking ID
    #Verify Particular field
    Comment    Verify Particular field    ${SheetName}    Borrower Tracking ID    ${linesCount}
    Comment    Verify Particular field    ${SheetName}    Deal ID    ${linesCount}

TC010_CS_WBS_REGIONS_DAILY
    #Invoke Test case from Test data sheet
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #step1
    #Open Text file
    Setup Text file    C:\\sandy\\servicecredit_flatfileframework\\Test data for files\\FP\\TC10.TXT
    ${linesCount}    Get Line Count    ${file}
    @{lines}    Split To Lines    ${file}
    Set Suite Variable    @{lines}
    #2. Verify Header
    Verifying Header record
    #3. Verifing duplicate records and duplicate unique fields
    Check duplicates records
    #Step4
    Comment    Verify record presented in extract file    ${Search_Finance_Request_No}
    #5. Verifiying fixed length file
    Setup Mapping File    ${mappingFile}
    log    ${SheetName}
    Fetch last row data from Mapping sheet    ${SheetName}
    Comment    Verifying fixed length file    ${file}    ${End Position}    ${linesCount}
    #6. Verify sequence and number of columns in the extracted File.
    #7. Verify the start & end position of each field
    Verify the start and end position of each field    ${SheetName}    ${linesCount}
    #8. Verifying no of records
    Verify records count    ${linesCount}
    #9. Verification of Character fields
    Verification of Character fields    ${SheetName}    ${linesCount}
    #10. Verification of Numeric fields
    Verifying Number Properties    ${SheetName}    ${linesCount}
    #11. Verification of Date fields
    Verification of Date fields    ${SheetName}    ${linesCount}
    #Verify 1st field
    Verify Particular field    ${SheetName}    Record Type    ${linesCount}
    #Verify 2nd field
    Verify Particular field    ${SheetName}    Region ID    ${linesCount}
    #Verify 3rd field
    Verify Particular field    ${SheetName}    Region Code    ${linesCount}
    #Verify 4th field
    Verify Particular field    ${SheetName}    Region Name    ${linesCount}
    #Verify 5th field
    Verify Particular field    ${SheetName}    Start Date    ${linesCount}
    #Verify 6th field
    Verify Particular field    ${SheetName}    End Date    ${linesCount}
    #Verify 7th field
    Verify Particular field    ${SheetName}    Country Code    ${linesCount}
    #Verify 8th field
    Verify Particular field    ${SheetName}    Country ID    ${linesCount}
    #12. Verify Trailer
    Verify Trailer record    ${linesCount}
    #13. Verify that there no records without Region ID in the extract file
    Comment    Verify Borrower ID exists for all records    ${SheetName}    ${linesCount}    Region ID

TC037_CS_WFS_FINANCE_PROGRAMS_DAILY
    #Invoke Test case from Test data sheet
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #step1
    #Open Text file
    Setup Text file    C:\\sandy\\servicecredit_flatfileframework\\Test data for files\\FP\\tc37.TXT
    ${linesCount}    Get Line Count    ${file}
    @{lines}    Split To Lines    ${file}
    Set Suite Variable    @{lines}
    #2. Verify Header
    Verifying Header record
    #3. Verifing duplicate records and duplicate unique fields
    Check duplicates records
    #Step4
    Verify record presented in extract file    ${Search_Finance_Request_No}
    #5. Verifiying fixed length file
    Setup Mapping File    ${mappingFile}
    log    ${SheetName}
    Fetch last row data from Mapping sheet    ${SheetName}
    Comment    Verifying fixed length file    ${file}    ${End Position}    ${linesCount}
    #6. Verify sequence and number of columns in the extracted File.
    #7. Verify the start & end position of each field
    Verify the start and end position of each field    ${SheetName}    ${linesCount}
    #8. Verifying no of records
    Verify records count    ${linesCount}
    #9. Verification of Character fields
    Verification of Character fields    ${SheetName}    ${linesCount}
    #10. Verification of Numeric fields
    Verifying Number Properties    ${SheetName}    ${linesCount}
    #11. Verification of Date fields
    Verification of Date fields    ${SheetName}    ${linesCount}
    #Verify 1st field
    Verify Particular field    ${SheetName}    Record Type    ${linesCount}
    #Verify 2nd field
    Verify Particular field    ${SheetName}    Finance Program ID    ${linesCount}
    #Verify 3rd field
    Verify Particular field    ${SheetName}    Product Name    ${linesCount}
    #Verify 4th field
    Verify Particular field    ${SheetName}    Product Code    ${linesCount}
    #12. Verify Trailer
    Verify Trailer record    ${linesCount}
    #13. Verify that there no records without Region ID in the extract file
    Verify Borrower ID exists for all records    ${SheetName}    ${linesCount}    Country ID

TC034_CS_WFS_FINANCE_PROGRAMS
    #Invoke Test case from Test data sheet
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #step1
    #Open Text file
    Setup Text file    C:\\sandy\\servicecredit_flatfileframework\\Test data for files\\tc34.TXT
    ${linesCount}    Get Line Count    ${file}
    @{lines}    Split To Lines    ${file}
    Set Suite Variable    @{lines}
    #2. Verify Header
    Verifying Header record
    #3. Verifing duplicate records and duplicate unique fields
    Check duplicates records
    #Step4
    Verify record presented in extract file    ${Search_Finance_Request_No}
    #5. Verifiying fixed length file
    Setup Mapping File    ${mappingFile}
    log    ${SheetName}
    Fetch last row data from Mapping sheet    ${SheetName}
    Comment    Verifying fixed length file    ${file}    ${End Position}    ${linesCount}
    #6. Verify sequence and number of columns in the extracted File.
    #7. Verify the start & end position of each field
    Verify the start and end position of each field    ${SheetName}    ${linesCount}
    #8. Verifying no of records
    Verify records count    ${linesCount}
    #9. Verification of Character fields
    Verification of Character fields    ${SheetName}    ${linesCount}
    #10. Verification of Numeric fields
    Verifying Number Properties    ${SheetName}    ${linesCount}
    #11. Verification of Date fields
    Verification of Date fields    ${SheetName}    ${linesCount}
    #Verify 1st field
    Verify Particular field    ${SheetName}    Record Type    ${linesCount}
    #Verify 2nd field
    Verify Particular field    ${SheetName}    Finance Program ID    ${linesCount}
    #Verify 3rd field
    Verify Particular field    ${SheetName}    Product Name    ${linesCount}
    #Verify 4th field
    Verify Particular field    ${SheetName}    Product Code    ${linesCount}
    #12. Verify Trailer
    Verify Trailer record    ${linesCount}
    #13. Verify that there no records without Region ID in the extract file
    Verify Borrower ID exists for all records    ${SheetName}    ${linesCount}    Country ID

TC035_CS.WFS_PRICING_INDEX.TXT
    #Invoke Test case from Test data sheet
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #step1
    #Open Text file
    Setup Text file    C:\\sandy\\servicecredit_flatfileframework\\Test data for files\\tc35.TXT
    ${linesCount}    Get Line Count    ${file}
    @{lines}    Split To Lines    ${file}
    Set Suite Variable    @{lines}
    #2. Verify Header
    Verifying Header record
    #3. Verifing duplicate records and duplicate unique fields
    Check duplicates records
    #Step4
    Verify record presented in extract file    ${Search_Finance_Request_No}
    #5. Verifiying fixed length file
    Setup Mapping File    ${mappingFile}
    log    ${SheetName}
    Fetch last row data from Mapping sheet    ${SheetName}
    Comment    Verifying fixed length file    ${file}    ${End Position}    ${linesCount}
    #6. Verify sequence and number of columns in the extracted File.
    #7. Verify the start & end position of each field
    Verify the start and end position of each field    ${SheetName}    ${linesCount}
    #8. Verifying no of records
    Verify records count    ${linesCount}
    #9. Verification of Character fields
    Verification of Character fields    ${SheetName}    ${linesCount}
    #10. Verification of Numeric fields
    Verifying Number Properties    ${SheetName}    ${linesCount}
    #11. Verification of Date fields
    Verification of Date fields    ${SheetName}    ${linesCount}
    #Verify 1st field
    Verify Particular field    ${SheetName}    Record Type    ${linesCount}
    #Verify 2nd field
    Verify Particular field    ${SheetName}    Pricing Index ID    ${linesCount}
    #Verify 3rd field
    Verify Particular field    ${SheetName}    Pricing Index Name    ${linesCount}
    #Verify 4th field
    Verify Particular field    ${SheetName}    Pricing Index Description    ${linesCount}
    Verify Particular field    ${SheetName}    TERM 1    ${linesCount}
    Verify Particular field    ${SheetName}    TERM 2    ${linesCount}
    Verify Particular field    ${SheetName}    TERM 3    ${linesCount}
    Verify Particular field    ${SheetName}    TERM 4    ${linesCount}
    Verify Particular field    ${SheetName}    TERM 5    ${linesCount}
    Verify Particular field    ${SheetName}    TERM 6    ${linesCount}
    Verify Particular field    ${SheetName}    TERM 7    ${linesCount}
    Verify Particular field    ${SheetName}    TERM 8    ${linesCount}
    Verify Particular field    ${SheetName}    TERM 9    ${linesCount}
    Verify Particular field    ${SheetName}    TERM 10    ${linesCount}
    Verify Particular field    ${SheetName}    TERM 11    ${linesCount}
    Verify Particular field    ${SheetName}    TERM 12    ${linesCount}
    Verify Particular field    ${SheetName}    TERM 13    ${linesCount}
    Verify Particular field    ${SheetName}    TERM 14    ${linesCount}
    Verify Particular field    ${SheetName}    TERM 15    ${linesCount}
    #12. Verify Trailer
    Verify Trailer record    ${linesCount}
    #13. Verify that there no records without Region ID in the extract file
    Verify Borrower ID exists for all records    ${SheetName}    ${linesCount}    Country ID

TC009_CS_WBS_PRINCIPALITIES_IM
    #Invoke Test case from Test data sheet
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #step1
    #Open Text file
    Setup Text file    C:\\sandy\\servicecredit_flatfileframework\\Test data for files\\IM\\CS.WBS_PRINCIPALITIES.TXT
    ${linesCount}    Get Line Count    ${file}
    @{lines}    Split To Lines    ${file}
    Set Suite Variable    @{lines}
    #2. Verify Header
    Verifying Header record
    #Verifying whethter record has BDY
    Verifying Record has BDY for IM
    #3. Verifing duplicate records and duplicate unique fields
    Check duplicates records
    #5. Verifiying fixed length file
    Setup Mapping File    ${mappingFile}
    log    ${SheetName}
    Fetch last row data from Mapping sheet    ${SheetName}
    Comment    Verifying fixed length file    ${file}    ${End Position}    ${linesCount}
    #6. Verify sequence and number of columns in the extracted File.
    #7. Verify the start & end position of each field
    Verify the start and end position of each field    ${SheetName}    ${linesCount}
    #8. Verifying no of records
    Verify records count    ${linesCount}
    #9. Verification of Character fields
    Verification of Character fields    ${SheetName}    ${linesCount}
    #10. Verification of Numeric fields
    Verifying Number Properties    ${SheetName}    ${linesCount}
    #11. Verification of Date fields
    Verification of Date fields    ${SheetName}    ${linesCount}
    #Verify 1st field
    Verify Particular field    ${SheetName}    Principality ID    ${linesCount}
    #Verify 2nd field
    Verify Particular field    ${SheetName}    Principality Code    ${linesCount}
    #Verify 3rd field
    Verify Particular field    ${SheetName}    Principality Name    ${linesCount}
    #Verify 4th field
    Verify Particular field    ${SheetName}    Region Code    ${linesCount}
    Verify Particular field    ${SheetName}    Region ID    ${linesCount}
    #12. Verify Trailer
    Verify Trailer record    ${linesCount}
    #13. Verify that there no records without Region ID in the extract file
    Verify Borrower ID exists for all records    ${SheetName}    ${linesCount}    Country ID

TC008_CS_APPLICATION_DECISIONS_IM
    #Invoke Test case from Test data sheet
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #step1
    #Open Text file
    Setup Text file    C:\\sandy\\servicecredit_flatfileframework\\Test data for files\\IM\\CS.APPLICATION_DECISIONS.TXT
    ${linesCount}    Get Line Count    ${file}
    @{lines}    Split To Lines    ${file}
    Set Suite Variable    @{lines}
    #2. Verify Header
    Verifying Header record
    #Verifying whethter record has BDY
    Verifying Record has BDY for IM
    #3. Verifing duplicate records and duplicate unique fields
    Check duplicates records
    #5. Verifiying fixed length file
    Setup Mapping File    ${mappingFile}
    log    ${SheetName}
    Fetch last row data from Mapping sheet    ${SheetName}
    Comment    Verifying fixed length file    ${file}    ${End Position}    ${linesCount}
    #6. Verify sequence and number of columns in the extracted File.
    #7. Verify the start & end position of each field
    sample check    ${SheetName}    ${linesCount}
    Comment    Verify the start and end position of each field    ${SheetName}    ${linesCount}
    #8. Verifying no of records
    Verify records count    ${linesCount}
    #9. Verification of Character fields
    Verification of Character fields    ${SheetName}    ${linesCount}
    #10. Verification of Numeric fields
    Verifying Number Properties    ${SheetName}    ${linesCount}
    #11. Verification of Date fields
    Verification of Date fields    ${SheetName}    ${linesCount}
    #Verify 1st field
    Verify Particular field    ${SheetName}    Borrower Tracking ID    ${linesCount}
    #Verify 2nd field
    Verify Particular field    ${SheetName}    Deal ID    ${linesCount}
    #Verify 3rd field
    Verify Particular field    ${SheetName}    Decision ID    ${linesCount}
    #Verify 4th field
    Verify Particular field    ${SheetName}    Decision Reason ID    ${linesCount}
    Verify Particular field    ${SheetName}    Decision By    ${linesCount}
    Verify Particular field    ${SheetName}    Reason Code    ${linesCount}
    Verify Particular field    ${SheetName}    Reason Comments    ${linesCount}
    Verify Particular field    ${SheetName}    BMO Decision Code    ${linesCount}
    Verify Particular field    ${SheetName}    Decision Type    ${linesCount}
    #12. Verify Trailer
    Verify Trailer record    ${linesCount}
    #13. Verify that there no records without Region ID in the extract file
    Verify Borrower ID exists for all records    ${SheetName}    ${linesCount}    Country ID

TC011_CS_RELATIONS_COLLATERAL_OWNER
    #Invoke Test case from Test data sheet
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #step1
    #Open Text file
    Setup Text file    C:\\sandy\\servicecredit_flatfileframework\\Test data for files\\IM\\CS.RELATIONS_COLLATERAL_OWNER.TXT
    ${linesCount}    Get Line Count    ${file}
    @{lines}    Split To Lines    ${file}
    Set Suite Variable    @{lines}
    #2. Verify Header
    Verifying Header record
    #Verifying whethter record has BDY
    Verifying Record has BDY for IM
    #3. Verifing duplicate records and duplicate unique fields
    Check duplicates records
    #5. Verifiying fixed length file
    Setup Mapping File    ${mappingFile}
    log    ${SheetName}
    Fetch last row data from Mapping sheet    ${SheetName}
    Comment    Verifying fixed length file    ${file}    ${End Position}    ${linesCount}
    #6. Verify sequence and number of columns in the extracted File.
    #7. Verify the start & end position of each field
    sample check    ${SheetName}    ${linesCount}
    Comment    Verify the start and end position of each field    ${SheetName}    ${linesCount}
    #8. Verifying no of records
    Verify records count    ${linesCount}
    #9. Verification of Character fields
    Verification of Character fields    ${SheetName}    ${linesCount}
    #10. Verification of Numeric fields
    Verifying Number Properties    ${SheetName}    ${linesCount}
    #11. Verification of Date fields
    Verification of Date fields    ${SheetName}    ${linesCount}
    #Verify 1st field
    Verify Particular field    ${SheetName}    Borrower Tracking ID    ${linesCount}
    #Verify 2nd field
    Verify Particular field    ${SheetName}    Collateral ID    ${linesCount}
    #Verify 3rd field
    Verify Particular field    ${SheetName}    Owner Tracking ID    ${linesCount}
    #Verify 4th field
    Verify Particular field    ${SheetName}    Guarantee Amount    ${linesCount}
    Verify Particular field    ${SheetName}    Guarantee Amount Type    ${linesCount}
    Verify Particular field    ${SheetName}    Guarantee Type    ${linesCount}
    Verify Particular field    ${SheetName}    Ownership Percentage    ${linesCount}
    Verify Particular field    ${SheetName}    Owner Tracking ID    ${linesCount}
    #12. Verify Trailer
    Verify Trailer record    ${linesCount}
    #13. Verify that there no records without Region ID in the extract file
    Verify Borrower ID exists for all records    ${SheetName}    ${linesCount}    Country ID

TC032_CS_WBS_PRINCIPALITIES
    #Invoke Test case from Test data sheet
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #step1
    #Open Text file
    Setup Text file    C:\\sandy\\servicecredit_flatfileframework\\Test data for files\\TIBCO\\BMOCLR.CLP1.TXT
    ${linesCount}    Get Line Count    ${file}
    @{lines}    Split To Lines    ${file}
    Set Suite Variable    @{lines}
    #2. Verify Header
    Verifying Header record
    #Verifying whethter record has BDY
    Verifying Record has BDY for IM
    #3. Verifing duplicate records and duplicate unique fields
    Check duplicates records
    #5. Verifiying fixed length file
    Setup Mapping File    C:\\sandy\\servicecredit_flatfileframework\\Test data for files\\TIBCO\\CLR_ComC_TIBCO_Mapping_v1.9.xls
    log    ${SheetName}
    Fetch last row data from Mapping sheet    ${SheetName}
    Comment    Verifying fixed length file    ${file}    ${End Position}    ${linesCount}
    #6. Verify sequence and number of columns in the extracted File.
    #7. Verify the start & end position of each field
    sample check    ${SheetName}    ${linesCount}
    Comment    Verify the start and end position of each field    ${SheetName}    ${linesCount}
    #8. Verifying no of records
    Verify records count    ${linesCount}
    #9. Verification of Character fields
    Verification of Character fields    ${SheetName}    ${linesCount}
    #10. Verification of Numeric fields
    Verifying Number Properties    ${SheetName}    ${linesCount}
    #11. Verification of Date fields
    Verification of Date fields    ${SheetName}    ${linesCount}
    #Verify 1st field
    Verify Particular field    ${SheetName}    Principality ID    ${linesCount}
    #Verify 2nd field
    Verify Particular field    ${SheetName}    Principality Code    ${linesCount}
    #Verify 3rd field
    Verify Particular field    ${SheetName}    Principality Name    ${linesCount}
    #Verify 4th field
    Verify Particular field    ${SheetName}    Region Code    ${linesCount}
    Verify Particular field    ${SheetName}    Region ID    ${linesCount}
    #12. Verify Trailer
    Verify Trailer record    ${linesCount}
    #13. Verify that there no records without Region ID in the extract file
    Comment    Verify Borrower ID exists for all records    ${SheetName}    ${linesCount}    Country ID

TC014_CS_APPLICATION_GRP_LEAD_ENTITY_IM
    #Invoke Test case from Test data sheet
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #step1
    #Open Text file
    Setup Text file    C:\\sandy\\servicecredit_flatfileframework\\Test data for files\\IM\\CS.APPLICATION_GRP_LEAD_ENTITY.TXT
    ${linesCount}    Get Line Count    ${file}
    @{lines}    Split To Lines    ${file}
    Set Suite Variable    @{lines}
    #2. Verify Header
    Verifying Header record
    #Verifying whethter record has BDY
    Verifying Record has BDY for IM
    #3. Verifing duplicate records and duplicate unique fields
    Check duplicates records
    #5. Verifiying fixed length file
    Setup Mapping File    ${mappingFile}
    log    ${SheetName}
    Fetch last row data from Mapping sheet    ${SheetName}
    Comment    Verifying fixed length file    ${file}    ${End Position}    ${linesCount}
    #6. Verify sequence and number of columns in the extracted File.
    #7. Verify the start & end position of each field
    sample check    ${SheetName}    ${linesCount}
    Comment    Verify the start and end position of each field    ${SheetName}    ${linesCount}
    #8. Verifying no of records
    Verify records count    ${linesCount}
    #9. Verification of Character fields
    Verification of Character fields    ${SheetName}    ${linesCount}
    #10. Verification of Numeric fields
    Verifying Number Properties    ${SheetName}    ${linesCount}
    #11. Verification of Date fields
    Verification of Date fields    ${SheetName}    ${linesCount}
    #Verify 1st field
    Verify Particular field    ${SheetName}    Group Member Tracking ID    ${linesCount}
    #Verify 2nd field
    Verify Particular field    ${SheetName}    Lead Entity    ${linesCount}
    #Verify 3rd field
    Verify Particular field    ${SheetName}    Filler    ${linesCount}
    #12. Verify Trailer
    Verify Trailer record    ${linesCount}
    #13. Verify that there no records without Region ID in the extract file
    Comment    Verify Borrower ID exists for all records    ${SheetName}    ${linesCount}    Country ID

TC016_CS_BMO_USER_LEND_LIMITS
    #Invoke Test case from Test data sheet
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #step1
    #Open Text file
    Setup Text file    C:\\sandy\\servicecredit_flatfileframework\\Test data for files\\IM\\CS.BMO_USER_LEND_LIMITS.TXT
    ${linesCount}    Get Line Count    ${file}
    @{lines}    Split To Lines    ${file}
    Set Suite Variable    @{lines}
    #2. Verify Header
    Verifying Header record
    #Verifying whethter record has BDY
    Verifying Record has BDY for IM
    #3. Verifing duplicate records and duplicate unique fields
    Check duplicates records
    #5. Verifiying fixed length file
    Setup Mapping File    ${mappingFile}
    log    ${SheetName}
    Fetch last row data from Mapping sheet    ${SheetName}
    Comment    Verifying fixed length file    ${file}    ${End Position}    ${linesCount}
    #6. Verify sequence and number of columns in the extracted File.
    #7. Verify the start & end position of each field
    sample check    ${SheetName}    ${linesCount}
    Comment    Verify the start and end position of each field    ${SheetName}    ${linesCount}
    #8. Verifying no of records
    Verify records count    ${linesCount}
    #9. Verification of Character fields
    Verification of Character fields    ${SheetName}    ${linesCount}
    #10. Verification of Numeric fields
    Verifying Number Properties    ${SheetName}    ${linesCount}
    #11. Verification of Date fields
    Verification of Date fields    ${SheetName}    ${linesCount}
    #Verify 1st field
    Verify Particular field    ${SheetName}    Lending Limit ID    ${linesCount}
    #Verify 2nd field
    Verify Particular field    ${SheetName}    Base-Gov    ${linesCount}
    #Verify 3rd field
    Verify Particular field    ${SheetName}    Base - NBFI    ${linesCount}
    Verify Particular field    ${SheetName}    Base - C&I    ${linesCount}
    Verify Particular field    ${SheetName}    UDL - Gov    ${linesCount}
    Verify Particular field    ${SheetName}    UDL - NBFI    ${linesCount}
    Verify Particular field    ${SheetName}    UDL - C&I    ${linesCount}
    Verify Particular field    ${SheetName}    C/A - Gov    ${linesCount}
    Verify Particular field    ${SheetName}    C/A - NBFI    ${linesCount}
    Verify Particular field    ${SheetName}    C/A - C&I    ${linesCount}
    Verify Particular field    ${SheetName}    R/WO - Gov    ${linesCount}
    Verify Particular field    ${SheetName}    R/WO - NBFI    ${linesCount}
    Verify Particular field    ${SheetName}    R/WO - C&I    ${linesCount}
    Verify Particular field    ${SheetName}    UC/A - Gov    ${linesCount}
    Verify Particular field    ${SheetName}    UC/A - NBFI    ${linesCount}
    Verify Particular field    ${SheetName}    UC/A - C&I    ${linesCount}
    Verify Particular field    ${SheetName}    UR/WO - NBFI    ${linesCount}
    Verify Particular field    ${SheetName}    UR/WO - C&I    ${linesCount}
    Verify Particular field    ${SheetName}    Dream Limit    ${linesCount}
    Verify Particular field    ${SheetName}    Limit Archive    ${linesCount}
    #12. Verify Trailer
    Verify Trailer record    ${linesCount}
    #13. Verify that there no records without Region ID in the extract file
    Comment    Verify Borrower ID exists for all records    ${SheetName}    ${linesCount}    Country ID

TC017_CS.Collateral Security Docs
    #Invoke Test case from Test data sheet
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #step1
    #Open Text file
    Setup Text file    C:\\sandy\\servicecredit_flatfileframework\\Test data for files\\IM\\CS.COLLATERAL_SEC_DOCS1.TXT
    ${linesCount}    Get Line Count    ${file}
    @{lines}    Split To Lines    ${file}
    Set Suite Variable    @{lines}
    #2. Verify Header
    Verifying Header record
    #Verifying whethter record has BDY
    Verifying Record has BDY for IM
    #3. Verifing duplicate records and duplicate unique fields
    Check duplicates records
    #5. Verifiying fixed length file
    Setup Mapping File    ${mappingFile}
    log    ${SheetName}
    Fetch last row data from Mapping sheet    ${SheetName}
    Comment    Verifying fixed length file    ${file}    ${End Position}    ${linesCount}
    #6. Verify sequence and number of columns in the extracted File.
    #7. Verify the start & end position of each field
    sample check    ${SheetName}    ${linesCount}
    Comment    Verify the start and end position of each field    ${SheetName}    ${linesCount}
    #8. Verifying no of records
    Verify records count    ${linesCount}
    #9. Verification of Character fields
    Verification of Character fields    ${SheetName}    ${linesCount}
    #10. Verification of Numeric fields
    Verifying Number Properties    ${SheetName}    ${linesCount}
    #11. Verification of Date fields
    Verification of Date fields    ${SheetName}    ${linesCount}
    #Verify 1st field
    Verify Particular field    ${SheetName}    CSTMR_TRACKING_NO    ${linesCount}
    #Verify 2nd field
    Verify Particular field    ${SheetName}    CLT_ID    ${linesCount}
    #Verify 3rd field
    Verify Particular field    ${SheetName}    SECURITY_DOC_ID    ${linesCount}
    Verify Particular field    ${SheetName}    REG_NUMBER_B    ${linesCount}
    Verify Particular field    ${SheetName}    REG_AMNT_B    ${linesCount}
    Verify Particular field    ${SheetName}    DAT_OF_EXEC_B    ${linesCount}
    Verify Particular field    ${SheetName}    N_N_FLAG_B    ${linesCount}
    Verify Particular field    ${SheetName}    TBO_CODE_B    ${linesCount}
    Verify Particular field    ${SheetName}    COUNTRY_B    ${linesCount}
    Verify Particular field    ${SheetName}    REGION_CODE_B    ${linesCount}
    Verify Particular field    ${SheetName}    STATUS_CODE_B    ${linesCount}
    Verify Particular field    ${SheetName}    DATE_REGISTERED_B    ${linesCount}
    Verify Particular field    ${SheetName}    STATUS_CODE_B    ${linesCount}
    Verify Particular field    ${SheetName}    UC/A - Gov    ${linesCount}
    Verify Particular field    ${SheetName}    UC/A - NBFI    ${linesCount}
    Verify Particular field    ${SheetName}    UC/A - C&I    ${linesCount}
    Verify Particular field    ${SheetName}    UR/WO - NBFI    ${linesCount}
    Verify Particular field    ${SheetName}    UR/WO - C&I    ${linesCount}
    Verify Particular field    ${SheetName}    Dream Limit    ${linesCount}
    Verify Particular field    ${SheetName}    Limit Archive    ${linesCount}
    #12. Verify Trailer
    Verify Trailer record    ${linesCount}
    #13. Verify that there no records without Region ID in the extract file
    Comment    Verify Borrower ID exists for all records    ${SheetName}    ${linesCount}    Country ID

TC018_CS_CONNECTION_SUMMARY
    #Invoke Test case from Test data sheet
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #step1
    #Open Text file
    Setup Text file    C:\\sandy\\servicecredit_flatfileframework\\Test data for files\\IM\\CS.CONNECTION_SUMMARY1.TXT
    ${linesCount}    Get Line Count    ${file}
    @{lines}    Split To Lines    ${file}
    Set Suite Variable    @{lines}
    #2. Verify Header
    Verifying Header record
    #Verifying whethter record has BDY
    Verifying Record has BDY for IM
    #3. Verifing duplicate records and duplicate unique fields
    Check duplicates records
    #5. Verifiying fixed length file
    Setup Mapping File    ${mappingFile}
    log    ${SheetName}
    Fetch last row data from Mapping sheet    ${SheetName}
    Comment    Verifying fixed length file    ${file}    ${End Position}    ${linesCount}
    #6. Verify sequence and number of columns in the extracted File.
    #7. Verify the start & end position of each field
    sample check    ${SheetName}    ${linesCount}
    Comment    Verify the start and end position of each field    ${SheetName}    ${linesCount}
    #8. Verifying no of records
    Verify records count    ${linesCount}
    #9. Verification of Character fields
    Verification of Character fields    ${SheetName}    ${linesCount}
    #10. Verification of Numeric fields
    Verifying Number Properties    ${SheetName}    ${linesCount}
    #11. Verification of Date fields
    Verification of Date fields    ${SheetName}    ${linesCount}
    #Verify 1st field
    Verify Particular field    ${SheetName}    Customer Tracking ID    ${linesCount}
    #Verify 2nd field
    Verify Particular field    ${SheetName}    Connected Authorized    ${linesCount}
    #Verify 3rd field
    Verify Particular field    ${SheetName}    Connected Applied For    ${linesCount}
    Verify Particular field    ${SheetName}    Connected Sales    ${linesCount}
    Verify Particular field    ${SheetName}    Overall Sales    ${linesCount}
    Verify Particular field    ${SheetName}    Primary Connected Borrower Tracking ID    ${linesCount}
    Verify Particular field    ${SheetName}    Connection Name    ${linesCount}
    Verify Particular field    ${SheetName}    Number of Connected Entries    ${linesCount}
    Verify Particular field    ${SheetName}    Number of Related Entries    ${linesCount}
    Verify Particular field    ${SheetName}    Last Approved Finance Request No    ${linesCount}
    Verify Particular field    ${SheetName}    Entity UEN    ${linesCount}
    Verify Particular field    ${SheetName}    Connection UEN    ${linesCount}
    Verify Particular field    ${SheetName}    Connection MSE    ${linesCount}
    Verify Particular field    ${SheetName}    Connection Manager    ${linesCount}
    Verify Particular field    ${SheetName}    Business Group    ${linesCount}
    #12. Verify Trailer
    Verify Trailer record    ${linesCount}
    #13. Verify that there no records without Region ID in the extract file
    Comment    Verify Borrower ID exists for all records    ${SheetName}    ${linesCount}    Country ID

TC036_CS_ADDRESS
    #Invoke Test case from Test data sheet
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #step1
    #Open Text file
    Setup Text file    C:\\sandy\\servicecredit_flatfileframework\\Test data for files\\IM\\CS.ADDRESS1.TXT
    ${linesCount}    Get Line Count    ${file}
    @{lines}    Split To Lines    ${file}
    Set Suite Variable    @{lines}
    #2. Verify Header
    Verifying Header record
    #Verifying whethter record has BDY
    Verifying Record has BDY for IM
    #3. Verifing duplicate records and duplicate unique fields
    Check duplicates records
    #5. Verifiying fixed length file
    Setup Mapping File    ${mappingFile}
    log    ${SheetName}
    Fetch last row data from Mapping sheet    ${SheetName}
    Comment    Verifying fixed length file    ${file}    ${End Position}    ${linesCount}
    #6. Verify sequence and number of columns in the extracted File.
    #7. Verify the start & end position of each field
    sample check    ${SheetName}    ${linesCount}
    Comment    Verify the start and end position of each field    ${SheetName}    ${linesCount}
    #8. Verifying no of records
    Verify records count    ${linesCount}
    #9. Verification of Character fields
    Verification of Character fields    ${SheetName}    ${linesCount}
    #10. Verification of Numeric fields
    Verifying Number Properties    ${SheetName}    ${linesCount}
    #11. Verification of Date fields
    Verification of Date fields    ${SheetName}    ${linesCount}
    #Verify 1st field
    Verify Particular field    ${SheetName}    Address ID    ${linesCount}
    #Verify 2nd field
    Verify Particular field    ${SheetName}    Street Name    ${linesCount}
    #Verify 3rd field
    Verify Particular field    ${SheetName}    Street Number    ${linesCount}
    Verify Particular field    ${SheetName}    City    ${linesCount}
    Verify Particular field    ${SheetName}    Province/State    ${linesCount}
    Verify Particular field    ${SheetName}    Postal/ Zip Code    ${linesCount}
    Verify Particular field    ${SheetName}    Country    ${linesCount}
    Verify Particular field    ${SheetName}    Business Phone Number    ${linesCount}
    Verify Particular field    ${SheetName}    Business Phone Extension    ${linesCount}
    Verify Particular field    ${SheetName}    Email    ${linesCount}
    #12. Verify Trailer
    Verify Trailer record    ${linesCount}
    #13. Verify that there no records without Region ID in the extract file
    Comment    Verify Borrower ID exists for all records    ${SheetName}    ${linesCount}    Country ID

TC003_CS_APP_MILESTONE_STATUS
    #Invoke Test case from Test data sheet
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #step1
    #Open Text file
    Setup Text file    C:\\sandy\\servicecredit_flatfileframework\\Test data for files\\TIBCO\\TC003_CS_APP_MILESTONE_STATUS.TXT
    ${linesCount}    Get Line Count    ${file}
    @{lines}    Split To Lines    ${file}
    Set Suite Variable    @{lines}
    #2. Verify Header
    Verifying Header record
    #Verifying whethter record has BDY
    Verifying Record has BDY for IM
    #3. Verifing duplicate records and duplicate unique fields
    Check duplicates records
    #5. Verifiying fixed length file
    Setup Mapping File    C:\\sandy\\servicecredit_flatfileframework\\Test data for files\\TIBCO\\CLR_ComC_TIBCO_Mapping_v1.9.xls
    log    ${SheetName}
    Fetch last row data from Mapping sheet    ${SheetName}
    Comment    Verifying fixed length file    ${file}    ${End Position}    ${linesCount}
    #6. Verify sequence and number of columns in the extracted File.
    #7. Verify the start & end position of each field
    sample check    ${SheetName}    ${linesCount}
    Comment    Verify the start and end position of each field    ${SheetName}    ${linesCount}
    #8. Verifying no of records
    Verify records count    ${linesCount}
    #9. Verification of Character fields
    Verification of Character fields    ${SheetName}    ${linesCount}
    #10. Verification of Numeric fields
    Verifying Number Properties    ${SheetName}    ${linesCount}
    #11. Verification of Date fields
    Verification of Date fields    ${SheetName}    ${linesCount}
    #Verify 1st field
    Verify Particular field    ${SheetName}    ENTITY_MILESTONE_ID    ${linesCount}
    Verify Particular field    ${SheetName}    ENTITY_NO    ${linesCount}
    Verify Particular field    ${SheetName}    ENTITY_MILESTONE_CODE    ${linesCount}
    Verify Particular field    ${SheetName}    COMPLETED_BY_ID    ${linesCount}
    #Verify 2nd field
    Verify Particular field    ${SheetName}    MILESTONE_ACT_DATE    ${linesCount}
    #Verify 3rd field
    Verify Particular field    ${SheetName}    MILESTONE_COMP_DATE    ${linesCount}
    #Verify 4th field
    Verify Particular field    ${SheetName}    Region Code    ${linesCount}
    Verify Particular field    ${SheetName}    Region ID    ${linesCount}
    #12. Verify Trailer
    Verify Trailer record    ${linesCount}
    #13. Verify that there no records without Region ID in the extract file
    Comment    Verify Borrower ID exists for all records    ${SheetName}    ${linesCount}    Country ID

TC004_CS_LIST_LOOKUPS
    #Invoke Test case from Test data sheet
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #step1
    #Open Text file
    Setup Text file    C:\\sandy\\servicecredit_flatfileframework\\Test data for files\\TIBCO\\ListLookups.TXT
    ${linesCount}    Get Line Count    ${file}
    @{lines}    Split To Lines    ${file}
    Set Suite Variable    @{lines}
    #2. Verify Header
    Verifying Header record
    #Verifying whethter record has BDY
    Verifying Record has BDY for IM
    #3. Verifing duplicate records and duplicate unique fields
    Check duplicates records
    #5. Verifiying fixed length file
    Setup Mapping File    C:\\sandy\\servicecredit_flatfileframework\\Test data for files\\TIBCO\\CLR_ComC_TIBCO_Mapping_v1.9.xls
    log    ${SheetName}
    Fetch last row data from Mapping sheet    ${SheetName}
    Comment    Verifying fixed length file    ${file}    ${End Position}    ${linesCount}
    #6. Verify sequence and number of columns in the extracted File.
    #7. Verify the start & end position of each field
    sample check    ${SheetName}    ${linesCount}
    Comment    Verify the start and end position of each field    ${SheetName}    ${linesCount}
    #8. Verifying no of records
    Verify records count    ${linesCount}
    #9. Verification of Character fields
    Verification of Character fields    ${SheetName}    ${linesCount}
    #10. Verification of Numeric fields
    Verifying Number Properties    ${SheetName}    ${linesCount}
    #11. Verification of Date fields
    Verification of Date fields    ${SheetName}    ${linesCount}
    #Verify 1st field
    Verify Particular field    ${SheetName}    List Lookup ID    ${linesCount}
    #Verify 2nd field
    Verify Particular field    ${SheetName}    List Lookup Item ID    ${linesCount}
    #Verify 3rd field
    Verify Particular field    ${SheetName}    List Lookup Name    ${linesCount}
    #Verify 4th field
    Verify Particular field    ${SheetName}    List Lookup Description    ${linesCount}
    Verify Particular field    ${SheetName}    Related Lookup ID    ${linesCount}
    Verify Particular field    ${SheetName}    List Lookup Item Description    ${linesCount}
    Verify Particular field    ${SheetName}    List Lookup Item Code Value    ${linesCount}
    Verify Particular field    ${SheetName}    List Lookup Item Category    ${linesCount}
    Verify Particular field    ${SheetName}    Related Value Code    ${linesCount}
    #12. Verify Trailer
    Verify Trailer record    ${linesCount}
    #13. Verify that there no records without Region ID in the extract file
    Comment    Verify Borrower ID exists for all records    ${SheetName}    ${linesCount}    Country ID

TC001_DEFT Fee File Construction_Application Withdrawn_Document Preparation Fee on Closing
    #Invoke Test case from Test data sheet
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #step1
    #Open Text file
    Setup Text file    C:\\sandy\\servicecredit_flatfileframework\\Test data for files\\DEFT\\BMOCLR.CLP.TXT
    ${linesCount}    Get Line Count    ${file}
    @{lines}    Split To Lines    ${file}
    Set Suite Variable    @{lines}
    #2. Verify Header
    Verifying Header record_DEFT
    #Verifying whethter record has BDY
    Comment    Verifying Record has BDY for IM
    #3. Verifing duplicate records and duplicate unique fields
    Check duplicates records
    #5. Verifiying fixed length file
    Setup Mapping File    C:\\sandy\\servicecredit_flatfileframework\\Test data for files\\DEFT\\DEFT Test Data1.xls
    log    ${SheetName}
    ${SheetCredit}    Set Variable    Credit
    Verifying Header record_DEFT
    Verifying Credit and Debit Records    ${SheetName}    ${linesCount}
    Verifying Debit values and Credit values    ${SheetName}    ${linesCount}    ${SheetCredit}
    Comment    Fetch last row data from Mapping sheet    ${SheetName}
    Comment    Verifying fixed length file    ${file}    ${End Position}    ${linesCount}
    #6. Verify sequence and number of columns in the extracted File.
    #7. Verify the start & end position of each field
    Comment    sample check    ${SheetName}    ${linesCount}
    Comment    Comment    Verify the start and end position of each field    ${SheetName}    ${linesCount}
    Comment    #8. Verifying no of records
    Comment    Verify records count    ${linesCount}
    Comment    #9. Verification of Character fields
    Comment    Verification of Character fields    ${SheetName}    ${linesCount}
    Comment    #10. Verification of Numeric fields
    Comment    Verifying Number Properties    ${SheetName}    ${linesCount}
    Comment    #11. Verification of Date fields
    Comment    Verification of Date fields    ${SheetName}    ${linesCount}
    Comment    #Verify 1st field
    Comment    Verify Particular field    ${SheetName}    Group Member Tracking ID    ${linesCount}
    Comment    #Verify 2nd field
    Comment    Verify Particular field    ${SheetName}    Lead Entity    ${linesCount}
    Comment    #Verify 3rd field
    Comment    Verify Particular field    ${SheetName}    Filler    ${linesCount}
    Comment    #12. Verify Trailer
    Comment    Verify Trailer record    ${linesCount}
    Comment    #13. Verify that there no records without Region ID in the extract file
    Comment    Comment    Verify Borrower ID exists for all records    ${SheetName}    ${linesCount}    Country ID
