# Selections (Get some data)

Selections are separated in this system into their own application (DLL) since they can be called from any location. They are also closer to the bottom of the application hierarchy for this particular reason.

In the Clarion environment, browse, form, and select work through the shared data buffer definitions and the File Manager (FM). Most of the time you can just work with what is generated. You are getting a piece of reference data from one table to another table.

For this system there was a slightly different choice. For each table defined in the dictionary there is an **ALIAS** definition consistently named to be used for the selection procedure. An **ALIAS** table uses a different buffer definition than the original table definition. This gives you two buffer definitions that can be used simultaneously.

Some reference selection procedures return either a **GUID** or **CODE**. This makes it simple to get reference data into a table.


[Code](https://github.com/RobertArtigas/RES_Docs) 
[Wiki](https://github.com/RobertArtigas/RES_Docs/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)
