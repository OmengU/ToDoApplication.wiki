# Overview
frontend_lit is a web-based frontend. As the name implies, it uses [Lit](https://lit.dev/) instead of regular javascript/HTML. Lit is a frontend component library for javascript/typescript (this project uses the latter) that allows the developer to easily create [Web Components](https://developer.mozilla.org/en-US/docs/Web/API/Web_components). These components can be (once created) used like any other HTML Element if the corresponding .ts file is included. Here is the index.html for this application:
```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <script type="module" src="./components/MainComponent.ts"></script>
    <script type="module" src="./components/ToDoList.ts"></script>
    <script type="module" src="./components/AddToDo.ts"></script>
    <script type="module" src="./components/ToDoElement.ts"></script>
    <script type="module" src="./components/ThemeSwitcher.ts"></script>
    <link rel="stylesheet" href="global.scss">
    <title>ToDoApplication</title>
</head>
<body>
    <main-element></main-element>
</body>
</html>
```
Because all other components are included in the **main-element** component, the HTML Markup is rather short. The general structure of a Lit component will not be explained here. It this information is needed, it can be found in the official [Lit documentation](https://lit.dev/docs/components/overview/). This page will focus on the structure of the client and the code. CSS and HTML markup will be mostly excluded, due to not being the main focus of the project, which is the usage of APIs.
# Components
## main-element
![main-element](https://github.com/OmengU/ToDoApplication/blob/main/documentation/images/maincomponent.png)
The main-element is, as the name implies, the main component of the application. It represents the entire page. 
It has the following properties:
```ts
@property({ type: Boolean }) isLoadingGet: boolean = true;
@property({ type: Array }) todos: ToDo[] = [];
```
**isLoadingGet** is used to store the information, whether the ToDos have already been received from the database. If the data has not been received, the **render()** function will only render the following:
```ts
if (this.isLoadingGet) return html`<p>Loading...</p>`
```
The component also includes all functions for communicating with the API, except for the function using the POST endpoint, which is located in the **add-todo** component. All functions use the javascript [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API):

**getToDos():**
```typescript
async function getToDos(): Promise<ToDo[]> {
  const response = await fetch(URL);
  const data = await response.json();
  console.log(data);
  return data as ToDo[];
}
```

**deleteToDo(id):**
```typescript
async function deleteToDo(id: string){
  await fetch(`${URL}/${id}`, {
    method: 'DELETE'
  });
}
```

**setCompletedToDo(id):**
```typescript
async function setCompletedToDo(id: string){
  fetch(`${URL}/${id}/complete`, {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/json'
  },
})
  .then(response => response.json())
  .then((todo: ToDo) => {
    console.log('ToDo item completed:', todo);
  })
  .catch(error => console.error(error));
}
```

**updateToDoData(id, body):**
```typescript
async function updateToDoData(id: string, body : object): Promise<any> {
  try {
    const response = await fetch(`${URL}/${id}`, {
      method: 'PATCH',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(body),
    });
    const data = await response.json();

    return data;
  } catch (error) {
    console.error(error);
  }
}
```
The **URL** and the **ToDo** interface are stored in a separate typescript file and imported into the component files.

When loaded, the **connectedCallback()** function of the component is called. It calls the **getToDos()** method and sets the **todos** property to the return value of the GET-method and sets the **isLoadingGet** property to false afterwards (therefore the usage of **async**). The rest of the function from above are used in **event handlers**. The corresponding events are dispatched in other components. This is done in order to make the code more coherent and because other components directly rely on the **todos** property of **main-element**. Example (edit-event from **todo-element** component):
```typescript
async handleEditEvent(event: CustomEvent){
    console.log("handling edit event");
    await updateToDoData(event.detail.id, {title: event.detail.title, content: event.detail.content})
  }
```
The handlers are applied like this (**todo-list** component contains **todo-element**):
```html
<todo-list @delete-event=${this.handleDeleteEvent} @check-event=${this.handleCheckEvent} @edit-event=${this.handleEditEvent} .todos=${this.todos}></todo-list>
```

## add-todo
![add-todo](https://github.com/OmengU/ToDoApplication/blob/main/documentation/images/addtodo.png)
This component encompasses the part of the application responsible for creating new ToDos using the **POST endpoint** provided by the backend. Thus it also includes the function using the before mentioned endpoint:
```typescript
async function createToDo(body : object) : Promise<any>{
    const headers = { 'Content-Type': 'application/json' };
    console.log(body);

    try {
        const response = await fetch(URL, {
        method: 'POST',
        headers,
        body: JSON.stringify(body),
      });

      const data = await response.json();

      return data;
    } catch (error) {
      console.error(error);
    }
}
```
The data is entered through a form:
```html
<form @submit="${this.handleSubmit}">
      <div class="container">
        <div class="text-fields">
          <input type="text" placeholder="title" .value="${this.title}" @input="${(event: Event) => {this.title = (event.target as HTMLInputElement).value;}}">
          <textarea type="text" placeholder="content" .value="${this.content}" @input="${(event: Event) => {this.content = (event.target as HTMLInputElement).value;}}" @keyup="${(e: KeyboardEvent) => { if (e.key === 'Enter') { this.handleSubmit } }}"></textarea>
        </div>
        <div class="button">
          <button type="submit">✅</button>
        </div>
      </div>
    </form>
```
When the form is submitted, the handleSubmit() method is called. This function calls the createToDo(body) function and also dispatches and event to main-element, where the new ToDo is added to the local **todos** property, so that the change has an immediate effect on the frontend without having to reload the page (or GET the entire data from the database again).
```ts
async handleSubmit(event: SubmitEvent) {
   event.preventDefault();
   if(this.title.length > 0 && this.content.length > 0){
     const data = await createToDo({title: this.title, content: this.content});
     this.dispatchEvent(new CustomEvent('add-event', { detail: data }));
     this.title = "";
     this.content = "";
   }
```

## todo-list
![todo-list](https://github.com/OmengU/ToDoApplication/blob/main/documentation/images/todolist.png)
The todo-list component is used as a container for **todo-elements**. The todos property is passed through by the **main-element** and for each ToDo a **todo-element** is added.
```html
<div class=${this.todos.length > 0 ? "todos" : "todos-empty"}>
        ${this.todos.map((todo) => html`<todo-element .title=${todo.title} .content=${todo.content} .id=${todo.id} .iscompleted=${todo.isCompleted}></todo-element>`)}
    </div>
```
The check whether the **todos** property is empty is used to change between different HTML classes, which have their own styling (**todos-emtpy** class has no border)

## todo-element
![todo-element](https://github.com/OmengU/ToDoApplication/blob/main/documentation/images/todoelement.png)
The **todo-element** component encapsulates one ToDo. It also provides the functionality to **delete/edit/complete** (except for API usage, which is located in **main-element**) a Todo.

**delete:**
In order to delete a todo, the user merely has to click the delete button (bubbles and composed allow the event to "pass through" components):
```html
<button id="delete" @click="${() => {this.dispatchEvent(new CustomEvent('delete-event', { detail: this.id , bubbles: true, composed: true}))}}">❌</button>
```

**edit:**
The user can enter the edit mode by pressing the edit button:
```html
<button class="edit" @click="${() => {this.handleToggleEdit()}}">${this.isediting === false ? '✏️' : '❌'}</button>
```
The button display a ✏️ when not editing and an ❌ when editing. When editing, the button is used as a cancel button and the paragraphs displaying the title and content are changed into input fields through conditional rendering. A new confirm button also appears, which when clicked dispatches an event to the **main-element** containing the id and the new title/content.
```ts
handleEdit(event: SubmitEvent) {
      event.preventDefault();
      this.dispatchEvent(new CustomEvent('edit-event', {detail: {id: this.id, title: this.title, content: this.content}, bubbles: true, composed: true }));
      this.isediting = false;
  }
```
If the user decides to cancel the edit an press the ❌ button the locally stored title/content revert to their original state. This is achieved by the **handleToggleEdit()** function.
```ts
handleToggleEdit() {
  if (this.isediting) {
    this.title = this.originalTitle;
    this.content = this.originalContent;
  } else {
    this.originalTitle = this.title;
    this.originalContent = this.content;
  }
  this.isediting = !this.isediting;
}
```
This function stores the original values in separate properties when the user is in edit mode and changes the edit state.

**complete:**
In order to set a ToDo as complete, the user has to click the **check checkbox**. When clicked, an event is dispatched to the **main-element** and the checkbox is disabled, as the client only allow to set a ToDo as complete.
```html
<input id="check" type="checkbox" .checked=${this.iscompleted} ?disabled=${this.isdisabled} @change=${this.handlecheck}>
```
```ts
handlecheck(){
    this.dispatchEvent(new CustomEvent("check-event", {detail: this.id, bubbles: true, composed: true}));
    this.isdisabled = true;
}
```
## theme-switcher
![theme-switcher](https://github.com/OmengU/ToDoApplication/blob/main/documentation/images/themeswitcher.png)

The client provides both a **dark** and a **light theme**. in order to switch between the two, the user has to merely click the **theme-switcher button**
```html
<button @click="${this.switchTheme}">
        ${this.currentTheme === 'light' ? '🌚' : '🌞'}
</button>
```
The button uses a **moon** as a symbol for dark mode and a **sun** as a symbol for light mode. When pressed the theme property is changed and the new theme is stored to [LocalStorage](https://www.w3schools.com/html/html5_webstorage.asp)(allows for theme to be persistent even after page reloads) and the **global data-theme attribute** is set.
```ts
 private switchTheme() {
    const newTheme = this.currentTheme === 'dark' ? 'light' : 'dark';
    document.documentElement.setAttribute('data-theme', newTheme);
    this.currentTheme = newTheme;
    console.log("theme changed to " + this.currentTheme);
    localStorage.setItem('theme', JSON.stringify(newTheme));
    document.body.setAttribute('data-theme', newTheme);
  }
```
The corresponding css variables are stored in global .scss file.
```css
:root{
    --background-color: #0d1117;
    --text-color: white;
    --accent-color: #7d8590;
    --secondary-background-color: #161b22;
    --secondary-accent-color: #30363d;
    --color-rotate: 270deg;
    --color-invert: 100%;
  }
  
  [data-theme="light"]{
    --background-color: white;
    --text-color: black;
    --accent-color: #d0d7de;
    --secondary-background-color: #f6f8fa;
    --secondary-accent-color: #d0d7de;
    --color-rotate: 90deg;
    --color-invert: 0%;
  }
```
Light theme:
![light-theme](https://github.com/OmengU/ToDoApplication/blob/main/documentation/images/light.png)
# Responsive Design
The client also features a **mobile friendly** responsive design:

<img src="https://github.com/OmengU/ToDoApplication/blob/main/documentation/images/responsive.png" height="800px" />