# Translation Editor

![hero-screenshot-small](https://user-images.githubusercontent.com/2091902/208392770-bbae7dad-6f4c-4a1a-bdbe-6b559d1b878e.png)

Primary entry point of the application, the translation editor gives control over the structure of your translation files.

## Navigation Panel

At first, the left navigation panel lists the available locales and namespaces:

![image](https://user-images.githubusercontent.com/2091902/208393549-bbc984eb-4415-4079-901b-c71167bba5fd.png)

In this panel, you can also add and remove locales and namespaces:

Add locale | Remove locale
--- | --- 
![image](https://user-images.githubusercontent.com/2091902/208393886-c3cc5d9c-327a-4768-ac07-2f7e39557c6a.png) | ![image](https://user-images.githubusercontent.com/2091902/208393939-d9d892a7-ea7a-4891-b9fa-ffbd5dfde747.png)

Add Namespace | Remove namespace
--- | --- 
![image](https://user-images.githubusercontent.com/2091902/208393678-ba12d417-b789-4463-b0e4-b72abec956f4.png) | ![image](https://user-images.githubusercontent.com/2091902/208393725-0c79e0b9-45e5-4f92-aef5-e99b0ff08072.png)

## Current File Panel

This panel lets you edit your translation files in two different ways:

Form View | JSON View
--- | ---
![image](https://user-images.githubusercontent.com/2091902/208392236-f2e734a9-95a3-4b73-a48b-f5836d309e70.png) | ![image](https://user-images.githubusercontent.com/2091902/208392666-9a83072b-f908-433e-8697-4d03a864a2e9.png)

At any time, you can switch between these 2 views by clicking on the toggle icon placed at the right of the editor toolbar:

![image](https://user-images.githubusercontent.com/2091902/208395228-9b26bac4-d386-48dc-a3e2-59cb55832a04.png)

### Toolbar

![image](https://user-images.githubusercontent.com/2091902/208394815-cbeade15-0977-4025-a6a2-7ee27065059b.png)

Icon | Description
--- | ---
![image](https://user-images.githubusercontent.com/2091902/208395423-50ce5d93-ea77-4821-a114-b721a606df4e.png) | Import JSON namespace file in current locale
![image](https://user-images.githubusercontent.com/2091902/208395485-19889988-862e-465a-95e3-f83953c68326.png) | Export current namespace as JSON
![image](https://user-images.githubusercontent.com/2091902/208395581-c3801667-407e-4e6d-9535-f3ebabac8e02.png) | Copy current namespace as JSON
![image](https://user-images.githubusercontent.com/2091902/208396108-0e276a18-1ada-4ba0-b3de-e6480ebe5f19.png) | Spell-check settings
![image](https://user-images.githubusercontent.com/2091902/208396151-5fdcbfd8-29e8-4a16-bcfd-6234093cc935.png) | Show / Hide tree lines in Form view
![image](https://user-images.githubusercontent.com/2091902/208396390-9bda86d8-7ec6-4e28-bbd9-9449365acff8.png) | Switch between Form and JSON views

### Form View

The form view shows the content of your JSON translation files as a text input tree structure:

![image](https://user-images.githubusercontent.com/2091902/208397649-62441257-15d4-4aed-8b6f-58eee9fe5004.png)

When you start with an empty namespace, just click on the "Add top-level property" button to create a new property on top of your file:

![image](https://user-images.githubusercontent.com/2091902/208398377-0bd5f11a-de83-4ba3-9d04-1661d13e427e.png)

![image](https://user-images.githubusercontent.com/2091902/208398467-708fbd8d-a3be-465f-a739-21a90c99f7b0.png)

#### Dictionary / List

If the property is an object or array, you can add children by clicking on the `+` icon at the right of its name:

![image](https://user-images.githubusercontent.com/2091902/208398753-6151197f-413b-411c-a660-793263774400.png)

#### Text

If the property is a character string, a text input is displayed at the right of its name:

![image](https://user-images.githubusercontent.com/2091902/208399471-50f352de-a9a5-4920-9d50-eafe91d47546.png)

And at the right of this text input, you have access to some extra features:

Icon | Description
--- | ---
![image](https://user-images.githubusercontent.com/2091902/208399733-ee13cfab-e1ae-4c90-a6ce-0b5cc3751703.png) | Expands the current input in a dedicated modal.
![image](https://user-images.githubusercontent.com/2091902/208399770-4e8c363e-b425-4d2a-af34-dd11df12e3a7.png) | Translate default locale text to the current locale
![image](https://user-images.githubusercontent.com/2091902/208399819-334c2696-437a-4504-9c9a-1731034460a6.png) | Insert a variable reference
![image](https://user-images.githubusercontent.com/2091902/208399862-f680f02a-27d3-44ec-a090-48b0f0e4fb39.png) | Copy property path into clipboard
![image](https://user-images.githubusercontent.com/2091902/208399896-132a6c06-a14e-4d85-abfd-c4951265d802.png) | Clear current input value
![image](https://user-images.githubusercontent.com/2091902/208399934-130e75d3-0516-463e-8588-9a4689443d6d.png) | Remove property

### JSON View

Like VS Code? The app includes the same code editor so that you can quickly edit your JSON files in-case you need more control over their content.

![image](https://user-images.githubusercontent.com/2091902/208396994-52a6454c-b176-4364-86f2-00e3158c7eb7.png)

You can read details about its usage in the _[VS Code - Basic Editing](https://code.visualstudio.com/docs/editor/codebasics)_ documentation page.