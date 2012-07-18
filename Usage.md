Once _installed_, DMSF act as project module.
To use it, you must check DMSF in the projects settings under modules.

Once _enabled_, the search options are extended by a "Dmsf files" checkbox, that allows you to search DMSF content.

## Link to DMSF files
* {{dmsf(17)}} link to file with id 17
* {{dmsf(17,File)}} link to file with id 17 with link text "File"
* {{dmsf(17,File,10)}} link to file with id 17 with link text "File" and link pointing to revision 10 

The DMSF file/revision id can be found in the link for file/revision download.

## Link to DMSF folders
* {{dmsff(5)}} link to folder with id 5
* {{dmsff(5,Folder)}} link to folder with id 5 with link text "Folder" 

Just like with files, folder ids can be found in the links for folder opening.

h2. Publish DMSF syntax in wiki syntax help

Include the following in file <redmine_root>/public/help/wiki_syntax_detailed.html
## HTML
 ```html
<ul>
    <li>
        DMSF:
        <ul>
            <li><strong>{{dmsf(17)}}</strong> (link to file with id 17)</li>
            <li><strong>{{dmsf(17,File)}}</strong> (link to file with id 17 with link text "File")</li>
            <li><strong>{{dmsf(17,File,10)}}</strong> (link to file with id 17 with link text "File", pointing to rev 10)</li>
            <li><strong>{{dmsff(5)}}</strong> (link to folder with id 5)</li>
            <li><strong>{{dmsff(5,Folder)}}</strong> (link to folder with id 5 with link text "Folder")</li>
        </ul>
        DMSF file/revision id can be found in link for file/revision download.<br />
        DMSF folder id can be found in link for folder opening.
    </li>
</ul>
 ```
