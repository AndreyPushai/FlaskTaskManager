# FlaskTaskManager

## Steps to run:

1) Install requirements
2) Init DB if there is no one:
    run "flask init-db" command
3) Start the app:
    python app.py

    or 

    flask run

    Optionally "flask run --debug" to run in debug mode.

4) Works on localhost:5000

## Roadmap

- Make updating task in one table not in other page
- Make create/update check for empty value to forbid
- Add structure to have several Lists
- Make add task form to be more representable


## Version 0.5

- Fixed favicon.
- Updated design


## Version 0.4

- Remastered web representation. Added css-styles, updated html structure from tables to unordered lists.
- Updated work with web elements, added checkbox to mark tasks as completed.
- Fixed data representation.


## Version 0.3

Updated app.py
Updated readme instructions.

## Version 0.2

Made updates:
- Updated table styles;
- Added buttons instead of links for actions with tasks.

## Version 0.1

Repeated steps to understand how works Flask from online course on [YouTube](https://www.youtube.com/watch?v=Z1RJmh_OqeA)

Created Task Manager app:
- User can add, edit and delete tasks
- If the table is empty it shows text to create one.
