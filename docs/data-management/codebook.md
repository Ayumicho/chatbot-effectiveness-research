## Project Description
This study explores the impact of chatbots on SMEs' customer service through a mixed-methods approach, combining quantitative survey data and qualitative interviews. The research seeks to provide insights that can help SMEs optimize their customer service using chatbot technology while addressing constraints and customer satisfaction challenges.

More information in our [Research Proposal](https://edubuas-my.sharepoint.com/:w:/r/personal/236730_buas_nl/_layouts/15/Doc.aspx?sourcedoc=%7B9333DAC5-D825-4ED4-B38E-E0FAF44EAE6C%7D&file=Research%20Proposal.docx&action=default&mobileredirect=true&DefaultItemOpen=1&login_hint=232345%40buas.nl&ct=1726496333025&wdOrigin=OFFICECOM-WEB.START.EDGEWORTH&cid=ba791959-deda-42f1-84f3-97f91ff20c4a&wdPreviousSessionSrc=HarmonyWeb&wdPreviousSession=a77668c4-7de8-472c-b54f-67f28215b90b)


## Data Collection and Cleaning
### Collection of the raw data
- We gathered quantitative data using a structured online survey (Qualtrics) from adults (18+) who had previous chatbot experience(s) -> *[!more details later during project!]*
- The qualitative data was collected via semi-structured interviews with customers, employees and owners of SMEs. -> *[!more details later during project!]*

### Notes on the original (raw) data 
- Raw data from the questionnaire is stored in Qualtrics and can be exported as CSV files.
- Anonymity was ensured for survey participants.
- Interview transcripts are stored in a separate file and may require manual transcription and coding for analysis.


### Guide to create the tidy data file
- Create a folder called 'Data'
- Store survey data as raw_survey_data.csv
- Place interview transcripts in raw_interviews/
- Write a Python script to clean and process data. Save it as data_processing_script.py
- Save cleaned survey data as cleaned_survey_data.csv
- Save processed interview data as cleaned_qualitative_data.txt
- (Store analyzed interview themes in analyzed_qualitative_data.txt)

### Cleaning of the data
The raw data, both quantitative and qualitative, undergoes several steps to ensure it is ready for analysis:

Quantitative Data:
- Missing values are identified and handled.
- Outliers are identified and handled
- Variables are clearly named, consistent, and meaningful.
- Numeric variables are normalized where necessary to ensure compatibility across different scales.

Qualitative Data:
- Interview transcripts are cleaned by removing unnecessary noise.
- The cleaned data is then coded if necessary for key themes such as trust, customer expectations, loyalty, etc. (recorded as variables in the analyzed_qualitative_data.txt file)

The final cleaned dataset is structured with each column representing a distinct variable, ensuring a consistent format for analysis.

## Variables
### Description of the variables in the tiny_data.txt file

NOT YET APPLICABLE


### Variable 1
 - Name: <ins>gender</ins>
 - Description: Respondent's gender.
 - Measurement type: Nominal
 - Class: String
 - Unique values: "Male", "Female", "Non-binary", "Prefer to self-describe [(input)]", "Prefer not to say"
 - Construction schema: None. The entries are straightforward categorical labels without any complex structure or schema, simply reflecting the respondent's self-identified gender.


### Variable 2
 - Name: <ins>age_group</ins>
 - Description: Respondent's age group.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "18-24", "25-34", "35-44", "45-54", "55-64", "65-74", "75-84", "85 or older"
 - Construction schema: The entries are structured as categorical labels that indicate a range of ages, with each group representing a specific span of years.


### Variable 3
 - Name: <ins>nationality</ins>
 - Description: Respondent's nationality.
 - Measurement type: Nominal
 - Class: String
 - Unique values: Open question (expecting countries)
 - Construction schema: Entries are constructed as free-text responses, allowing respondents to provide their nationality in their own words without restrictions.


### Variable 4
 - Name: <ins>satisfaction_with_chatbots</ins>
 - Description: Respondent's level of satisfaction with chatbots' abilities to resolve issues.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Extremely dissatisfied", "Somewhat dissatisfied", "Neither satisfied nor dissatisfied", "Somewhat satisfied", "Extremely satisfied"
 - The responses can be coded numerically as follows respectively: (1, 2, 3, 4, 5) or (-2, -1, 0, 1, 2)
 - Construction schema: Entries are predefined categorical responses, allowing respondents to choose one of the five levels of satisfaction without the option for free-text input.


### Variable 5
 - Name: <ins>chatbot_solution_time</ins>
 - Description: Respondent's perception of the speed at which chatbots provide solutions to their issues.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Immediately", "Within a few minutes", "Took longer than expected", "The chatbot did not resolve my issue"
 - The responses can be coded numerically as follows respectively: (4, 3, 2, 1)
 - Construction schema: Entries are predefined categorical responses, allowing respondents to choose one of the four levels of perceived solution time without the option for free-text input.


### Variable 6
 - Name: <ins>feel_understood_by_chatbots</ins>
 - Description: Respondent's perception of whether they feel understood by chatbots during interactions.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Yes, completely", "Yes, somewhat", "No, not really", "Not at all"
 - The responses can be coded numerically as follows respectively: (4, 3, 2, 1) or (2, 1, -1, -2)
 - Construction schema: Entries are predefined categorical responses, allowing respondents to choose one of the four levels of perceived understanding without the option for free-text input.


### Variable 7
 - Name: <ins>main_cause_chatbot_failure</ins>
 - Description: The primary reason respondents identified for a chatbot's inability to address their problem.
 - Measurement type: Nominal
 - Class: String
 - Unique values: "The chatbot did not understand my question(s)", "The chatbot gave incorrect or irrelevant answers", "The chatbot redirected me to a human agent", "The chatbot failed due to technical issues", "Other [(input)]"
 - Construction schema: The first four entries are predefined categories, while the fifth option allows respondents to provide a free-text explanation for the cause of failure.


### Variable 8
 - Name: <ins>frequency_internet_use</ins>
 - Description: Frequency of Internet usage.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Never", "Rarely", "Monthly", "Weekly", "Daily"
 - Construction schema: Respondents indicate how often they use the Internet, reflecting their frequency of online engagement.


### Variable 9
 - Name: <ins>frequency_computer_use</ins>
 - Description: Frequency of computer usage.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Never", "Rarely", "Monthly", "Weekly", "Daily"
 - Construction schema: Respondents indicate how often they use a computer, reflecting their engagement with this technology.


### Variable 10
 - Name: <ins>frequency_smartphone_use</ins>
 - Description: Frequency of smartphone usage.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Never", "Rarely", "Monthly", "Weekly", "Daily"
 - Construction schema: Respondents indicate how often they use a smartphone, reflecting their engagement with this technology.


### Variable 11
 - Name: <ins>frequency_chatbot_use</ins>
 - Description: Frequency of chatbot usage.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Never", "Rarely", "Monthly", "Weekly", "Daily"
 - Construction schema: Respondents indicate how often they use chatbots, reflecting their engagement with this specific technology.


### Variable 12
 - Name: <ins>comfort_internet_use</ins>
 - Description: Level of comfort with using the Internet.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Very uncomfortable", "Uncomfortable", "Neutral", "Comfortable", "Very Comfortable"
 - Construction schema: Respondents rate their comfort level with using the Internet, reflecting their ease and confidence in online activities.


### Variable 13
 - Name: <ins>comfort_computer_use</ins>
 - Description: Level of comfort with using a computer.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Very uncomfortable", "Uncomfortable", "Neutral", "Comfortable", "Very Comfortable"
 - Construction schema: Respondents rate their comfort level with using a computer, reflecting their ease and confidence in performing tasks on a computer.


### Variable 14
 - Name: <ins>comfort_smartphone_use</ins>
 - Description: Level of comfort with using a smartphone.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Very uncomfortable", "Uncomfortable", "Neutral", "Comfortable", "Very Comfortable"
 - Construction schema: Respondents rate their comfort level with using a smartphone, reflecting their ease and confidence in performing tasks on a smartphone.


### Variable 15
 - Name: <ins>comfort_chatbot_use</ins>
 - Description: Level of comfort with using chatbots.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Very uncomfortable", "Uncomfortable", "Neutral", "Comfortable", "Very Comfortable"
 - Construction schema: Respondents rate their comfort level with using chatbots, reflecting their ease and confidence in interacting with automated systems.


### Variable 16
 - Name: <ins>clarity_of_chatbot_responses</ins>
 - Description: Respondents' perceptions of the clarity of chatbot responses to their questions in general.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Extremely unclear", "Somewhat unclear", "Neither clear nor unclear", "Somewhat clear", "Extremely clear"
 - The responses can be coded numerically as follows respectively: (1, 2, 3, 4, 5) or (-2, -1, 0, 1, 2)
 - Construction schema: The entries represent varying degrees of clarity, arranged in an ordered scale from unclear to clear.


### Variable 17
 - Name: <ins>clarity_satisfaction</ins>
 - Description: Respondents' overall satisfaction with the clarity of chatbot responses.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Extremely dissatisfied", "Somewhat dissatisfied", "Neither satisfied nor dissatisfied", "Somewhat satisfied", "Extremely satisfied"
 - The responses can be coded numerically as follows respectively: (1, 2, 3, 4, 5) or (-2, -1, 0, 1, 2)
 - Construction schema: The entries represent varying degrees of satisfaction regarding the clarity of chatbot responses, arranged in an ordered scale from dissatisfaction to satisfaction.


### Variable 18
 - Name: <ins>clarity_contribution_to_resolve</ins>
 - Description: Respondents' perception of the extent to which the clarity of chatbot responses contributes to resolving their issues.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "None at all", "A little", "A moderate amount", "A lot", "A great deal"
 - The responses can be coded numerically as follows respectively: (1, 2, 3, 4, 5) or (-2, -1, 0, 1, 2)
 - Construction schema: The entries represent varying degrees of perceived contribution of chatbot clarity towards resolving issues, arranged in an ordered scale from no contribution to a significant contribution.


### Variable 19
 - Name: <ins>quick_response_satisfaction</ins>
 - Description: Respondents' overall satisfaction with the ability of chatbots to provide quick responses to common inquiries.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Extremely dissatisfied", "Somewhat dissatisfied", "Neither satisfied nor dissatisfied", "Somewhat satisfied", "Extremely satisfied"
 - The responses can be coded numerically as follows respectively: (1, 2, 3, 4, 5) or (-2, -1, 0, 1, 2)
 - Construction schema: The entries represent varying degrees of satisfaction regarding the chatbot's response speed to common inquiries, arranged in an ordered scale from extreme dissatisfaction to extreme satisfaction.


### Variable 20
 - Name: <ins>chatbot_reduce_human_need</ins>
 - Description: Respondents' perceptions of how a chatbot's ability to handle common questions affects the necessity for human customer service.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Significantly reduces", "Reduces a little", "Neither reduces nor increases", "Increases a little", "Significantly increases"
 - The responses can be coded numerically as follows respectively: (5, 4, 3, 2, 1) or (2, 1, 0, -1, -2)
 - Construction schema: The entries represent varying perceptions of the chatbot's efficiency in handling common inquiries and its effect on the need for human intervention, arranged in an ordered scale from significant reduction to significant increase.


### Variable 21
 - Name: <ins>issues_experienced_chatbots_smb</ins>
 - Description: Issues experienced by respondents when using chatbots from small businesses (select all that apply).
 - Measurement type: Nominal
 - Class: String
 - Unique values: "The chatbot doesn’t understand my questions or queries.", "Responses are too slow or unhelpful.", "It’s difficult to connect with a human representative if needed.", "The chatbot feels impersonal and not user-friendly.", "The chatbot doesn’t handle complex requests well."
 - Construction schema: Each entry in this variable will represent a distinct issue selected by the respondent. For instance, if a respondent indicates that they experienced both "Responses are too slow or unhelpful" and "The chatbot feels impersonal and not user-friendly," the variable will contain these two distinct issues as separate entries.


### Variable 22
 - Name: <ins>effectiveness_chatbots_vs_human</ins>
 - Description: Overall rating of the effectiveness of chatbots in understanding and resolving inquiries compared to human customer services.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Not effective at all", "Slightly effective", "Moderately effective", "Very effective", "Extremely effective"
 - The responses can be coded numerically as follows respectively: (1, 2, 3, 4, 5)
 - Construction schema: The entries were constructed using a scale that indicates the perceived effectiveness of chatbots in comparison to human customer service. Each numeric code corresponds to a specific level of effectiveness, allowing respondents to express their opinions on a continuum from very ineffective to extremely effective.


### Variable 23
 - Name: <ins>recommend_business_chatbot</ins>
 - Description: The likelihood of recommending a business to others based on the experience with its chatbot for customer service.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Extremely unlikely", "Somewhat unlikely", "Neither likely nor unlikely", "Somewhat likely", "Extremely likely"
 - The responses can be coded numerically as follows respectively: (1, 2, 3, 4, 5) or (-2, -1, 0, 1, 2)
 - Construction schema: Entries reflect a scale measuring the likelihood of recommending a business based on chatbot experiences. Numeric codes correspond to levels of likelihood, facilitating analysis of customer satisfaction and potential recommendations.


### Variable 24
 - Name: <ins>choose_company_chatbot_experience</ins>
 - Description: The impact of a positive experience with a chatbot on the likelihood of choosing the company over its competitors.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Definitely not", "Probably not", "May or may not", "Probably yes", "Definitely yes"
 - The responses can be coded numerically as follows respectively: (1, 2, 3, 4, 5) or (-2, -1, 0, 1, 2)
 - Construction schema: Entries reflect a scale assessing how a positive chatbot experience influences customer choice over competitors. Numeric codes represent levels of likelihood, allowing for comparative analysis of customer preferences and company competitiveness.


### Variable 25
 - Name: <ins>chatbot_resolve_trust</ins>
 - Description: The effect of a chatbot's ability to resolve issues on the respondent's trust in the company.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Significantly decreases my trust", "Somewhat decreases my trust", "No effect on my trust", "Somewhat increases my trust", "Significantly increases my trust"
 - The responses can be coded numerically as follows respectively: (1, 2, 3, 4, 5) or (-2, -1, 0, 1, 2)
 - Construction schema: Entries represent a scale measuring the relationship between the chatbot's effectiveness in resolving issues and the trust it instills in the company. Numeric codes are assigned to each level of trust impact, facilitating analysis of customer trust dynamics based on chatbot performance.


### Variable 26
 - Name: <ins>negative_experience_service_reduction</ins>
 - Description: The likelihood of reducing usage of the company's services after a negative experience with the chatbot.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Extremely likely", "Somewhat likely", "Neither likely nor unlikely", "Somewhat unlikely", "Extremely unlikely"
 - The responses can be coded numerically as follows respectively: (5, 4, 3, 2, 1) or (2, 1, 0, -1, -2)
 - Construction schema: Entries reflect the likelihood of service reduction based on a negative chatbot experience, with numeric codes assigned to quantify responses. This schema allows for analysis of the impact of chatbot interactions on customer retention and service usage.


### Variable 27
 - Name: <ins>competitor_switching_likelihood</ins>
 - Description: The likelihood of switching to a competitor if the chatbot consistently fails to resolve issues.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Extremely likely", "Somewhat likely", "Neither likely nor unlikely", "Somewhat unlikely", "Extremely unlikely"
 - The responses can be coded numerically as follows respectively: (5, 4, 3, 2, 1) or (2, 1, 0, -1, -2)
 - Construction schema: Entries indicate the likelihood of switching to a competitor due to unsatisfactory chatbot performance, with numeric codes assigned to quantify responses. This schema facilitates the assessment of customer retention and competitive behavior influenced by chatbot interactions.


### Variable 28
 - Name: <ins>chatbot_authenticity_perception</ins>
 - Description: The impact of interacting with a chatbot rather than a human assistant on the perception of the brand's authenticity.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Negatively", "Somewhat negatively", "No impact", "Somewhat positively", "Positively"
 - The responses can be coded numerically as follows respectively: (1, 2, 3, 4, 5) or (-2, -1, 0, 1, 2)
 - Construction schema: Entries capture the perceived effect of chatbot interactions on brand authenticity, with numeric codes assigned for clarity in measuring customer sentiments toward brand identity.


### Variable 29
 - Name: <ins>chatbot_trust_impact</ins>
 - Description: The impact of interacting with a chatbot rather than a human assistant on trust in the brand.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Negatively", "Somewhat negatively", "No impact", "Somewhat positively", "Positively"
 - The responses can be coded numerically as follows respectively: (1, 2, 3, 4, 5) or (-2, -1, 0, 1, 2)
 - Construction schema: Entries indicate how chatbot interactions influence trust in the brand, with numeric codes facilitating the analysis of customer confidence levels in response to chatbot usage.


### Variable 30
 - Name: <ins>chatbot_professionalism_perception</ins>
 - Description: The impact of interacting with a chatbot rather than a human assistant on the perception of the brand’s professionalism.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Negatively", "Somewhat negatively", "No impact", "Somewhat positively", "Positively"
 - The responses can be coded numerically as follows respectively: (1, 2, 3, 4, 5) or (-2, -1, 0, 1, 2)
 - Construction schema: Entries reflect the perceived effect of chatbot interactions on brand professionalism, with numeric codes assigned to assess customer perceptions of the brand's competence and reliability.


### Variable 31
 - Name: <ins>human_assistant_preference_reasons</ins>
 - Description: The main reasons respondents prefer interacting with a human assistant over a chatbot.
 - Measurement type: Nominal
 - Class: String
 - Unique values: "More empathy", "Better understanding", "Trust", "Personal connection", "Professionalism", "Other [(input)]"
 - Construction schema: Entries include various reasons for preferring human interaction, with numeric codes for the first five options and an open text field for any additional reasons respondents may provide. This structure allows for both categorical analysis and qualitative insights from the open-ended responses.


### Variable 32
 - Name: <ins>chatbot_service_quality_association</ins>
 - Description: The association respondents have between the use of a chatbot and the perceived quality of service compared to interacting with a human assistant.
 - Measurement type: Ordinal
 - Class: String
 - Unique values: "Lower", "No difference", "Higher"
 - The responses can be coded numerically as follows respectively: (1, 2, 3) or (-1, 0, 1)
 - Construction schema: Entries indicate respondents' perceptions of service quality related to chatbot use versus human interaction, allowing for a straightforward comparison of attitudes towards chatbot effectiveness in service quality.


### Variable 33
 - Name: <ins>preference_chatbot_vs_human_high_end_brand</ins>
 - Description: The preferred mode of interaction when contacting a high-end brand, whether through a chatbot or a human assistant.
 - Measurement type: Nominal
 - Class: String
 - Unique values: "Chatbot", "Doesn't matter", "Human"
 - Construction schema: Responses reflect the respondents' preferences for interaction methods with high-end brands, indicating how brand perception influences the choice between chatbot and human assistant.

## Sources
Cordero, J., Barba-Guaman, L., & Guamán, F. (2022). Use of chatbots for customer service in MSMEs. Applied Computing and Informatics. https://doi.org/10.1108/aci-06-2022-0148

## Annex
Codebook Version 1 -> 24/09/2024