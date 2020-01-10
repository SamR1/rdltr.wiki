**rdltr** is a self-hostable read-it later web application: save articles for later reading.

## Features
- add article from an URL: **rdltr** get only article content (server-side scraping).

![application screenshot](https://raw.githubusercontent.com/SamR1/rdltr/master/docs/screenshot-add.png)

- articles can be marked as **read**.
- articles can be marked as **favorite**.
- articles can be organized into categories and tagged (**categories** and **tags** can be modified in **Settings**). If the category is not specified, the article is added in the default category.
- a keywords **search** is available.

![application screenshot](https://raw.githubusercontent.com/SamR1/rdltr/master/docs/screenshot.png)  

- it is also possible to add articles from FreshRSS. 
 
To add **rdtlr** share link, select "**wallabag v2**" and enter **rdltr** URL:  
![image](https://user-images.githubusercontent.com/3525167/71444788-51988280-2714-11ea-82aa-a77016ded10f.png)

The share link will be available in the feed item:  
![image](https://user-images.githubusercontent.com/3525167/71444847-d97e8c80-2714-11ea-855f-98769713846e.png)

- the registration of new users can be disabled with the environment variable `RDLTR_ALLOW_REGISTRATION` initialized to `false`.

## Web Extension
- A [Firefox add-on](https://addons.mozilla.org/en-US/firefox/addon/rdltr/) is available. It allows to add content from browser side.

![popup screenshot](https://raw.githubusercontent.com/SamR1/rdltr-addon/master/misc/popup.png)