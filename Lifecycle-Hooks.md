### ngOnInit
ngOnInit will be invoked when the component has initialized. This hook will be called only once after the first ngOnChanges. We can implement OnInit interface to use this hook. 

**Add the following codes** : <br>

 **app.component.html** 

   ```
   <app-parent></app-parent>
   ```

 **parent.component.html**
  
   ```
   <h1>Parent Component</h1>
   <app-child ></app-child>
   ```

 **child.component.html**

   `<h1>Child Component</h1>`

  **parent.component.ts**

    constructor() {
        console.log("Parent Constructor is called"); 
    }

    ngOnInit(): void {
        console.log("Parent OnInit is called");
    }

  **child.component.ts**
     
     constructor() { 
        console.log("Child Constructor is called");
     }
     
     ngOnInit(): void {
        console.log("Child OnInit is called");
     }

   **Output**
     
   <figure><img src="https://github.com/Siam777/angular-lifecycle/assets/48563560/8f706c93-1a4b-42eb-bc49-01e2715db335"/></figure>

   ![image](https://github.com/Siam777/angular-lifecycle/assets/48563560/8f706c93-1a4b-42eb-bc49-01e2715db335)
   


### ngOnDestroy
ngOnDestroy will be called once just before the component is removed from the DOM