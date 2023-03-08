**Problem:** Some customer sites will need to develop internal tools to help with parsing through large content collections in order to ID content that will not migrate. These are contained in disparate pieces of support documentation that needs consolidation into a reference table or list that can be used to parse out and ID problematic macros, differentiating them from macros that stand a better chance of migrating.

Long term accuracy of this list is not guaranteed as Atlassian marketplace vendors are constantly working to address the functionality mismatch arising from architectural differences between Server/DC products and Cloud.

# Atlassian macros
Identified in [https://confluence.atlassian.com/confcloud/converting-pages-to-the-new-editor-993930226.html](https://confluence.atlassian.com/confcloud/converting-pages-to-the-new-editor-993930226.html) noting that these macros may work in legacy confluence editor but not the new fabric editor.

* warning-macro - aka ac:structured-macro ac:name="warning"
* codeblock-macro - aka ac:structured-macro ac:name="code"


# ServiceRocket Scaffolding macros

Identified in [https://docs.servicerocket.com/scaffolding-cloud/knowledge-base/how-do-i-find-all-scaffolding-server-macros-that-s-not-converted-to-scaffolding-cloud-format-yet](https://docs.servicerocket.com/scaffolding-cloud/knowledge-base/how-do-i-find-all-scaffolding-server-macros-that-s-not-converted-to-scaffolding-cloud-format-yet) but restructured to set out as a list:

* text-data
* list-data
* table-data
* user-options
* date-data
* list-options
* repeating-data
* number-data
* content-options
* get-data
* excerpt-data
* eval-data
* attachment-data
* set-data
* attachment-options
* label-options
* group-data


# ServiceRocket Reporting macros

Identified in [https://docs.servicerocket.com/reporting/macro-reference](https://docs.servicerocket.com/reporting/macro-reference) but none of which will migrate, according to [https://docs.servicerocket.com/migration/confluence-server-to-confluence-cloud#ProdServer-1487733772](https://docs.servicerocket.com/migration/confluence-server-to-confluence-cloud#ProdServer-1487733772)

* And Filter
* Boolean Filter
* Boolean Sort
* Collection Filter
* Combining Reporter
* Content Filter
* Content Reporter
* Date Filter
* Date Sort
* Expanding Reporter
* Grouping Reporter
* Grouping Stats
* Local Reporter
* Natural Sort
* Number Filter
* Number Sort
* Or Filter
* Repeat Filter
* Report Block
* Report Body
* Report Column
* Report Empty
* Report Eval
* Report Footer
* Report Header
* Report Image
* Report Info
* Report Link
* Report List
* Report On
* Report Table
* Report Variable
* Report Wrapper
* Space Reporter
* Text Filter
* Text Sort
* User Filter
* User Group Reporter
* User Reporter