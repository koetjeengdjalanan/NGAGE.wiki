# Welcome to the NGAGE wiki

NGAGE is a project used as a semi automation solution for data formatting. NGAGE will take a bunch of CSV file and spewing out a ready to digest excel file. This application is still highly dependent on the code and can't be use in a highly customizable needs.

NGAGE is built from the ground up to meet one very niche needs by the first client. NGAGE use [CustomTKInter](https://github.com/TomSchimansky/CustomTkinter) extensively as the main UI framework / library and highly dependent on it.

> [!IMPORTANT]
> 🥳 Shout out to [CTK Dev Contributor](https://github.com/TomSchimansky/CustomTkinter/graphs/contributors) and Community. 🎉

## To Do list

Though this application can be use as is and work as intended in the developing stage, this is some of the improvement that can be implemented.

- [ ] CSV Sniffing
- [ ] Error code
- [ ] Error Handling
- [ ] General code cleaning

All of the list above is not necessarily hinder the purposes of the application in general.

## Files Input

NGAGE accepting a CSV file in a variety of encoding [(ref: filehelper.py:24-122)](https://github.com/koetjeengdjalanan/NGAGE/blob/main/helper/filehandler.py#L24C1-L24C9). But, to be safe, just use UTF-8 encoding which is widely acceptable as the standardized encoding for text file. If by any chance you are not sure which encoding your files is, you can use plenty of online converting services to ensure this application is run smoothly.

<details>
<summary>Encoding List</summary>

```python
...
self.encodingList: list = [
    "ascii",
    "big5",
    "big5hkscs",
    "cp037",
    "cp273",
    "cp424",
    "cp437",
    "cp500",
    "cp720",
    "cp737",
    "cp775",
    "cp850",
    "cp852",
    "cp855",
    "cp856",
    "cp857",
    "cp858",
    "cp860",
    "cp861",
    "cp862",
    "cp863",
    "cp864",
    "cp865",
    "cp866",
    "cp869",
    "cp874",
    "cp875",
    "cp932",
    "cp949",
    "cp950",
    "cp1006",
    "cp1026",
    "cp1125",
    "cp1140",
    "cp1250",
    "cp1251",
    "cp1252",
    "cp1253",
    "cp1254",
    "cp1255",
    "cp1256",
    "cp1257",
    "cp1258",
    "euc-jp",
    "euc-jis-2004",
    "euc-jisx0213",
    "euc-kr",
    "gb2312",
    "gbk",
    "gb18030",
    "hz",
    "iso2022-jp",
    "iso2022-jp-1",
    "iso2022-jp-2",
    "iso2022-jp-2004",
    "iso2022-jp-3",
    "iso2022-jp-ext",
    "iso2022-kr",
    "latin-1",
    "iso8859-2",
    "iso8859-3",
    "iso8859-4",
    "iso8859-5",
    "iso8859-6",
    "iso8859-7",
    "iso8859-8",
    "iso8859-9",
    "iso8859-10",
    "iso8859-11",
    "iso8859-13",
    "iso8859-14",
    "iso8859-15",
    "iso8859-16",
    "johab",
    "koi8-r",
    "koi8-t",
    "koi8-u",
    "kz1048",
    "mac-cyrillic",
    "mac-greek",
    "mac-iceland",
    "mac-latin2",
    "mac-roman",
    "mac-turkish",
    "ptcp154",
    "shift-jis",
    "shift-jis-2004",
    "shift-jisx0213",
    "utf-32",
    "utf-32-be",
    "utf-32-le",
    "utf-16",
    "utf-16-be",
    "utf-16-le",
    "utf-7",
    "utf-8",
    "utf-8-sig",
]
...
```

</details>

## Quick Look on The UI

To put your files address to be processed, this application use the text input with the behavior of a button.

![NGAGEUI](https://github.com/user-attachments/assets/97aadde4-a38f-4d87-beb9-ba6e3d84d862)

## Quick Troubleshoot

> [!TIP]
> The first time you open this application there will be `FileNotFoundError`, don't panic and see [this section](./UseCase.md#noltview).

If you by any reason encounter a crash while using NGAGE, Most of the time it's caused by wrong input. This problem is by no mean justify the dev lack of error handling and has been on the [list](#to-do-list). In the other hand, there are some work around we discovered to help the users. Don't hesitate to open issue or just shout to the dev if you get any issue.

### Rule of Thumb

As mention before many of the error and issue (crash) is caused by faulty input. If there should be an error or issue, the application will kill it self to prevent any further breakage after showing the error details in the crash logger window pop-up.

```mermaid

---
title: Quick-Self TroubleShoot
author: Martin Sambulare
---

flowchart LR
    start([Application<br>Crash]) --> when{when it <br>crashed?}
    when -->|Select<br>Lookup Table| ltErr[Check<br>Err Code<br>COM-LT-0001]
    when -->|On<br>Files Input| flErr[Check<br>Err Code<br>COM-FI-0001]
    ltErr --> still{Error<br>Persist?}
    flErr --> still{Error<br>Persist?}
    still --> |yes| when
    still --> |no| finish([Finish])

    click ltErr "https://github.com/koetjeengdjalanan/NGAGE/wiki/ERRCode#Lookup-Table---LT" "Common LT 0001" _blank
    click flErr "https://github.com/koetjeengdjalanan/NGAGE/wiki/ERRCode#File-Input---FI" "Common FI 0001" _blank

```

> [!NOTE]
> Some of the node can be clicked to refer you to the appropriate documentation page.

The devs are aware that the flowchart is very rudimentary and oversimplified.
