If you want an empty object of an interface, you can do just:

`var modal = <IModal>{};`

or

`modal: IModal = <IModal>{}`

or

If you are creating the "modal" variable elsewhere, and want to tell TypeScript it will all be done, you would use:

`declare var modal: IModal;`

If you want to create a variable that will actually be an instance of IModal in TypeScript you will need to define it fully.

`var modal: IModal = {`
    `content: '',`
    `form: '',`
    `href: '',`
    `$form: null,`
    `$message: null,`
    `$modal: null,`
    `$submits: null`
`};`