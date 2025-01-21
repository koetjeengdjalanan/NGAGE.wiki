# Usage and UI Flow

Mainly, there is two tabulate menu on the top of the UI to indicate which category of file output will be processed. Both the calculation from each tabulated menu has somewhat a same flow to reduce the learning curve. Simply put you just need to input any source file to be processed and fill every section from the UI as such.

> [!TIP]
> The first time you open this application there will be `FileNotFoundError`, don't panic and see [this section](#noltview).

## UI Flow

Most the usage flow is the same as the development stage is intended to have ease of use in mind.

```mermaid
---
title: General UI Flow
author: Martin Sambulare
---

flowchart LR
    start([Application<br>Start]) --> tabulate{Choose<br>Collection Type}
    tabulate --> Capacity & Availability --> form[/fill out form/]
    form --> confirm([confirm])

    click Capacity "https://github.com/koetjeengdjalanan/NGAGE/wiki/UseCase#capacity" "capacity" _self
    click Availability "https://github.com/koetjeengdjalanan/NGAGE/wiki/UseCase#availability" "availability" _self
```

## Usage

The dev are trying their hard to minimize the learning curve of using this application. Still there might something that is needed to be clarified.

### Tabulate Menu

Act as menu divider from each calculation / data formatting. Consisting of two separate report collection:

![NGAGEUI-Tab](https://github.com/user-attachments/assets/3c439c3d-90de-4867-95f1-3c3d2c351861)

* [Capacity](#capacity)
* [Availability](#capacity)

### Capacity

It is somewhat odd that some subsection is grouped under **Bandwidths In-Out** and other is their own group as subsection. This UI design is chosen because in the early development all the subsection has requirement. But as the development and request goes, the requirement and input grows thus the odd UI design choices.

![NGAGEUI-marked](https://github.com/user-attachments/assets/e7206afe-54ce-4b1e-a4e9-58ab62f4f8d2)

> Each color coded square has a number assigned to them and the explanations for each number.

#### 1. Capacity Tabulate Menu

See explanation [above](#tabulate-menu).

#### 2. Capacity Row Inputs

Row inputs is the main interaction in this application. The text input section on second and third column is acting like a button. The way you mainly interact and fill out the input with your source file is to click it. After clicking it, a new select file window will pop up. If by any chance you want to re-enter the selected files, just click the corresponding text input. Remember to just input a `.csv` or Comma Separated Value file only!

#### 3. Capacity Section Sheet

For every input subsection, there will be categorized based on which report is needed in the final reports collection. For instance: If you just need 3 out of all the available report, Then just fill out the subsection you need.

### Availability

Availability report collection generally has the same usage flow. The main different between them is, Availability collection take more than one files on input thus the button and not text input.

![NGAGEUI-Availability-Marked](https://github.com/user-attachments/assets/5f273e7a-d116-4019-833d-142517f0612b)

> Each color coded square has a number assigned to them and the explanations for each number.

#### 1. Availability Tabulate Menu

See explanation [above](#tabulate-menu).

#### 2. Availability Row Inputs

Row inputs is the main interaction in this application. The way you mainly interact and fill out the input with your source file is to click it. After clicking it, a new select file window will pop up. Remember to just input a `.csv` or Comma Separated Value file only!

#### 3. Availability Section Sheet

For every input subsection, there will be categorized based on which report is needed in the final reports collection. For instance: If you just need 3 out of all the available report, Then just fill out the subsection you need.

#### 4. Availability BSSB Settings

There is one more thing that differentiate this report collection with the other. This sub window is a settings for column generated for BSSB. Add, remove and search based on your needs. If you want to edit, just add new and delete the other. The list in it this settings is persistent and saved on local machine.

### Config

Config window will open on demand by clicking the config button on the most bottom-left section in the application. For up to the making of this documentation there is just one option that is available for you to config. `Delete Lookup Table` is corresponded with what Report Collection is currently open.

![NGAGEUI-Config](https://github.com/user-attachments/assets/892543e5-4c40-49ab-8285-4d6d77d2b9e1)

### NoLTView

This window is probably the first UI State you will encounter when first using this application. There is not much you can do in this state. The whole view acted as a button and you can click anywhere. After clicking it you wil prompted to choose which lookup table will be used as the basis of the report collection.

![NGAGEUI-NoLTView](https://github.com/user-attachments/assets/719ea4e3-4009-4150-91c5-d6f566fdfe3f)

> [!CAUTION]
> Only selected sheet title will be processed by this application. If by any chance you need a custom one, please **contact the developer**!

### Accepted Report in Collection

The list on the report collection is absolute. Though you can remove and add as needed, But you can't add something other then what already been listed here.

| Collection   | Reports           |
|--------------|-------------------|
| Capacity     | Branch            |
|              | Building          |
|              | Enterprise        |
|              | Extranet          |
|              | IDC               |
|              | PCLD              |
|              | F5                |
|              | Firewall_Resource |
|              | Firewall_BW       |
| Availability | Building          |
|              | BSSB              |
|              | Extranet          |
|              | Internet          |
