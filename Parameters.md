## Table of Contents
   * [DiscussionEmbed](#discussionembed)
   * [CommentCount](#commentcount)
   * [CommentEmbed](#commentembed)

## DiscussionEmbed  

| **Parameter** | **Children**   | **Description**                                                               |
|:--------------|:---------------|:------------------------------------------------------------------------------|
| shortname     |                | The unique identifier for your website as registered on Disqus                |
| config        |                | An object containing additional parameters specific to the current page       |
|               | url            | A unique URL for each page where Disqus is present                            |
|               | identifier     | A unique identifier for each page where Disqus is present                     |
|               | title          | A unique title for each page where Disqus is present                          |
|               | categoryID     | An ID for the category that will to be associated with the current page       |
|               | language       | A parameter for dynamically specifying the language for multilingual websites |


## CommentCount  

| **Parameter** | **Children**   | **Description**                                                         |
|:--------------|:---------------|:------------------------------------------------------------------------|
| shortname     |                | The unique identifier for your website as registered on Disqus          |
| config        |                | An object containing additional parameters specific to the current page |
|               | url            | A unique URL for each page where Disqus is present                      |
|               | identifier     | A unique identifier for each page where Disqus is present               |
|               | title          | A unique title for each page where Disqus is present                    |


## CommentEmbed

| **Parameter**      | **Description**                                                         |
|:-------------------|:------------------------------------------------------------------------|
| commentId          | The unique identifier for the embedded Disqus comment                   |
| showParentComment  | Specify whether the parent-comment will be displayed                    |
| showMedia          | Specify whether media will be included in the embedded comment          |
| width              | Specify the width of the embedded comment container                     |
| height             | Specify the height of the embedded comment container                    |

