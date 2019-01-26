XX. Create the 'questionnairetocomplete' folder.

XX. Within the 'questionnairetocomplete' folder add the file 'questionnairetocomplete.html' (ensure the file is spelt the same way as the folder).

XX. Add the following code to the 'questionnairetocomplete.html' file.

```html
<template>
    
    <h2 class="slds-text-align_center slds-text-heading_large slds-m-around_large">
            {json.Title}
    </h2>

    <template for:each={json.questions} for:item="question">
        <c-questionnaireanswer key={question.name} 
                               question={question}>
        </c-questionnaireanswer>
    </template>  
          
    <div class="slds-box slds-m-around_x-small">
        <div class="slds-grid slds-wrap">
            <div class="slds-size_2-of-3">
                <lightning-input  type="checkbox" 
                                  label="I accept the terms of use and participation in this questionnaire" 
                                  name="TandCs" 
                                  value=""></lightning-input>
            </div>
            <div class="slds-size_1-of-3">
                <div class="slds-text-align_right">
                    <lightning-button variant="brand" 
                                      label="Mark Complete" 
                                      title="Mark Complete" 
                                      icon-name="utility:answer"
                                      icon-position="left"                                    
                                      onclick={handleSaveClick} 
                                      class="slds-m-left_x-small">
                    </lightning-button>
                    <lightning-button variant="brand" 
                                      label="Back to Questionnaires" 
                                      title="Back to Questionnaires" 
                                      icon-name="utility:list"
                                      icon-position="left"                                    
                                      onclick={handleBackClick} 
                                      class="slds-m-left_x-small">
                    </lightning-button>
                </div>
            </div>
        </div>
    </div>

</template>
```

XX. Within the 'questionnairetocomplete' folder add the file 'questionnairetocomplete.js' (ensure the file is spelt the same way as the folder).

```javascript
import { LightningElement, track, api } from 'lwc';

export default class Questionnaire extends LightningElement {

    @api selectedQuestionnaireId;

    json = {
        "Title": "UAT Evaluation",
        "questions": [
              {
                "name": "QUEST-0001",
                "question__c": "1. I didn't experience issues in my database related to the performance of software, hardware or network.",
                "help_text__c": "This question relates to the main database as well as the CMS connector.",
                "options": "AgreeValues",
                "comment_available__c": "Yes"
              },
              {
                "name": "QUEST-0002",
                "question__c": "2. The combination of the UPK \"Try It\" mode and the business processes will be sufficient documentation for me to perform my day to day activities after the upgrade is complete",
                "help_text__c": "This question relates to the main database as well as the CMS connector.",
                "options": "AgreeValues",
                "comment_available__c": "Yes"
              },
              {
                "name": "QUEST-0003",
                "question__c": "3. The tests conducted during UAT and in homework were representative of the major business processes my institution will perform on a recurring basis.",
                "help_text__c": "This question relates to the main database as well as the CMS connector.",
                "options": "AgreeValues",
                "comment_available__c": "Yes"
              },
              {
                "name": "QUEST-0004",
                "question__c": "4. I didn't experience issues in my database related to the performance of software, hardware or network.",
                "help_text__c": "This question relates to the main database as well as the CMS connector.",
                "options": "AgreeValues",
                "comment_available__c": "Yes"
              },
              {
                "name": "QUEST-0005",
                "question__c": "5. I didn't experience issues in my database related to the performance of software, hardware or network.",
                "help_text__c": "This question relates to the main database as well as the CMS connector.",
                "options": "AgreeValues",
                "comment_available__c": "Yes"
              },
              {
                "name": "QUEST-0006",
                "question__c": "6. I didn't experience issues in my database related to the performance of software, hardware or network.",
                "help_text__c": "This question relates to the main database as well as the CMS connector.",
                "options": "AgreeValues",
                "comment_available__c": "Yes"
              }
          ]
      };


      @track clickedButtonLabel;
      @track status;

      handleSaveClick(event) {
          this.clickedButtonLabel = event.target.label;
      }
  
      handleBackClick() {
        this.status = 'clicked';

        // Creates the event with the contact ID data.
        const selectedEvent = new CustomEvent('closed');
        this.status = 'event set';

        // Dispatches the event.
        this.dispatchEvent(selectedEvent);
        this.status = 'event fired';
    }

}
```
