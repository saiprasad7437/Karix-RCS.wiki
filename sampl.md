### Path parameters
| Parameter      | Description | Type     | Required | Notes
| :---           | :---        | :---     | :---     | :---  
| wabaId      | WABD id for the templae       | string   | Required | |

### Body parameters

| Parameter      | Description | Type     | Required | Notes |
| :---           | :---        | :---     | :---     | :---  |
| template_name   | Name of the template  | string   | Required | |
| language     | Language type you are using in template | string   | Required | List of supported languages|
| category     | Category of the template | string   | Required | Valid values: TRANSACTIONAL, MARKETING, OTP |
| components     | Components in side template | Object   | Required | Valid values: [header](Header_component), body, footer, buttons. |
| {webhook}     | Components in side template | Object   | Required |  |
| {webhook}/url     | URL of the webhook | String   | Required |  |

#### Header component 

| Parameter      | Description | Type     | Required | Notes |
| :---           | :---        | :---     | :---     | :---  |
| type   | Type of the component  | string   | Required | |
| format   | Type of the header  | string   | Required | Valid values: TEXT, IMAGE, VIDEO, DOCUMENT |
| example   | Example of the header document  | Object   | Required | |
| header_handle   | URL for the document  | string   | Required | |

#### Body component 

| Parameter      | Description | Type     | Required | Notes |
| :---           | :---        | :---     | :---     | :---  |
| type   | Type of the component  | string   | Required | |
| text   | Text you want to add in the body  | string   | Required | |
| {example}  | Example for the body text  | Object   | optional | |
| {example}/body_text  | List of placeholders in body message | Array   | optional | |

#### Footer component 

| Parameter      | Description | Type     | Required | Notes |
| :---           | :---        | :---     | :---     | :---  |
| type   | Type of the component  | string   | Required | |
| text   | Text you want to add in the body  | string   | Required | |

#### Buttons component 

| Parameter      | Description | Type     | Required | Notes |
| :---           | :---        | :---     | :---     | :---  |
| type   | Type of the component  | String   | Required | |
| {buttons}   | Buttons object in the template  | Object   | Required | |
| {buttons}/type   | Type of the button  | String   | Required | Valid values: PHONE_NUMBER, URL |
| {buttons}/text   | Text of the button  | String   | Required |  |
| {buttons}/example | Sample payload for button | String   | Optional | | 