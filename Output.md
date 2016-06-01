# Output

This page describes what a crawler puts out.

This contains just the needed Information for further article-extraction.
For further information on the Database-Structure see [Database System](database_system).

So basically all you need is the `CurrentVersion`-Table of the Database and the HTML-files on your disk.

The `CurrentVersion`-Table consists of the following columns:

* `id : unsigned int` *(autoincrement-id)*
* `localPath : varchar(255)` *(relative link to HTML code in file system)*
* `modifiedDate : datetime` *(upload or modification date of article)*
* `downloadDate : datetime` *(datetime of storage in DB / file system)*
* `sourceDomain : varchar(255)`
* `url : varchar (2000)` *(URL of the downloaded file)*
* `hashedName : varchar(32)` *(for the file name)*
* `title : varchar(255)` *(content of the title-html-tag of news article)*
* `version : unsigned smallint` *(for the distinction of different downloads - you can directly see, how many versions of this article are downloaded before; direct access to a certain version)*
* `descendant : unsigned int` *(id of descendant version, not interesting for article extraction)*

The files on the Filesystem look in general like this:
Where article1 has a max. length of 30 characters as well as the hash.

```
.
└── YYYY
    └── MM
        └── DD
            ├── BASE_URL_1
            │   ├── article1_hash.html
            │   ├── article2_hash.html
            │   └── article3_hash.html
            │
            └── BASE_URL_2
                ├── article4_hash.html
                └── article5_hash.html
```

The following is an example of the file-structure and a correct table with it.

```
.
└── 2016
    └── 05
        └── 30
            ├── www.zeit.de
            │   ├── triftern-niederbayern-uebersch_bd15f03f4932d02cda9cc7d14f529d.html
            │   └── cdu-csu-union-parteien-streit-_85a284e12441e9546e933ecb44f824.html
            │
            └── panamapapers.sueddeutsche.de
                └── 5731dbb15632a39742ed3748_8de9a0524ea68617b45d172a54002e.html
```

| id | localPath                                                                                              |        modifiedDate | downloadDate        | sourceDomain                 | url                                                                                                             | hashedName                                               | title                                                                     | descendent |
|:--:|--------------------------------------------------------------------------------------------------------|--------------------:|---------------------|------------------------------|-----------------------------------------------------------------------------------------------------------------|----------------------------------------------------------|---------------------------------------------------------------------------|------------|
| 1  | ./2016/05/30/www.zeit.de/triftern-niederbayern-uebersch_bd15f03f4932d02cda9cc7d14f529d.html            | 2016-05-30 10:00:00 | 2016-05-30 10:00:00 | www.zeit.de                  | http://www.zeit.de/gesellschaft/zeitgeschehen/2016-06/triftern-niederbayern-ueberschwemmungen-katastrophenalarm | bd15f03f4932d02cda9cc7d14f529d3c1475a4ef93780f584c99fb7e | Triftern: Landrat ruft in Niederbayern Katastrophenfall aus | ZEIT ONLINE | NULL       |
| 2  | ./2016/05/30/www.zeit.de/cdu-csu-union-parteien-streit-_85a284e12441e9546e933ecb44f824.html            | 2016-05-30 10:00:01 | 2016-05-30 10:00:01 | www.zeit.de                  | http://www.zeit.de/politik/deutschland/2016-05/cdu-csu-union-parteien-streit-zitate                             | 85a284e12441e9546e933ecb44f824f105dcb58e475d407af66a807a | CDU/CSU: Man schlägt sich, man verträgt sich | ZEIT ONLINE                | NULL       |
| 3  | ./2016/05/30/panamapapers.sueddeutsche.de/5731dbb15632a39742ed3748_8de9a0524ea68617b45d172a54002e.html | 2016-05-30 10:00:02 | 2016-05-30 10:00:02 | panamapapers.sueddeutsche.de | http://panamapapers.sueddeutsche.de/articles/5731dbb15632a39742ed3748/                                          | 8de9a0524ea68617b45d172a54002ebe0578fbf4d4e86ee5612f7ee0 | Panama Papers: Elf Millionen Dokumente auf einen Blick                    | NULL       |
