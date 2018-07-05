If you want an empty object of an interface, you can do just:

`var modal = <IModal>{};`

or

`modal: IModal = <IModal>{}`

or

`var modal: IModal = {`
    `content: '',`
    `form: '',`
    `href: '',`
    `$form: null,`
    `$message: null,`
    `$modal: null,`
    `$submits: null`
`};`