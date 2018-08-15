Setup


# All the Web Elements are captured and stored in an excel file						
Set Suite Variable	${ScreenshotCounter}	1				
Set Suite Variable	${Delimiter_Tilde}	~				
Comment	${strLang}=	Get Selection From User	Select Language to execute	ENG	FRE	
Set Suite Variable	${strLang}	ENG				
Run Keyword If	'${strLang}'=='ENG'	Set Locator and Testdata File to ENG				
Run Keyword If	'${strLang}'=='FRE'	Set Locator and Testdata File to FRE				
SetupTestDataFile	${LocatorSetupFilename}					
@{Sheets}=	Get Sheet Names					
: FOR	${Sheet}	IN	@{Sheets}			
	GetTestcaseData	${Sheet}	Element_Locators			