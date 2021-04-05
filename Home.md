# GitHub Repo for the SWE-Project of Semester 4

## Used Technologies:
- **Backend:**
    - Python
        - [Version: 3.9.2](https://www.python.org/downloads/release/python-392/)
    - Django
        - [Version: 3.1.7](https://www.djangoproject.com/download/)
    - Database:
        - for development sqlite
        - can be changed in any time in the future
    - Testframework:
        - [unittest](https://docs.python.org/3/library/unittest.html)


- **Frontend:**
    - [Bootstrap 4 Framework](https://getbootstrap.com/docs/4.0/getting-started/introduction/)
    - References:
        - [W3Schools](https://www.w3schools.com/bootstrap4/default.asp)
        - [Cheat Sheet](https://hackerthemes.com/bootstrap-cheatsheet/)
    - Test framework:
        - [Jest](https://jestjs.io/)
      
- **Documentation**
    - latex

## Tools:
- **VSCode**
- **Plugins:**
    - Frontend:
        - html/CSS:
            - [IntelliSense for CSS Classes](https://marketplace.visualstudio.com/items?itemName=Zignd.html-css-class-completion)
                - ID: zignd.html-css-class-completion
        - bootstrap:
            - [Bootstrap 4, Font awesome,...](https://marketplace.visualstudio.com/items?itemName=thekalinga.bootstrap4-vscode)
                - ID: thekalinga.bootstrap4-vscode
                - Only adds snippets, not that useful
        - django-html:
            - [Django](https://marketplace.visualstudio.com/items?itemName=batisteo.vscode-django) 
                - ID: batisteo.vscode-django
                - adds django-html as new filetype (Highlights html and Django stuff)
                - To use emmet-snippets for html tags (usefull):
                    - Settings -> Emmet -> Include Languages -> Btn: "Add Item"
                    - Item: django-html; Value: html
    - Backend:
        - django
            - [pygraphviz](https://medium.com/@yathomasi1/1-using-django-extensions-to-visualize-the-database-diagram-in-django-application-c5fa7e710e16), for db visualization
    - Database:
        - [SQLite](https://marketplace.visualstudio.com/items?itemName=alexcvzz.vscode-sqlite)
            - ID: alexcvzz.vscode-sqlite
    - Git/GitHub:
        - [git-graph](https://marketplace.visualstudio.com/items?itemName=mhutchie.git-graph)
            - ID: mhutchie.git-graph
            - Adds a nice visualisation of git-history of all branches
        - [GitHub](https://marketplace.visualstudio.com/items?itemName=KnisterPeter.vscode-github)
            - ID: knisterpeter.vscode-github