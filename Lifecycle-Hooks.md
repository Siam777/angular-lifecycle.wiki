### ngOnInit
OnInit will be invoked when the component has initialized. This hook will be called only once after the first ngOnChanges. We can implement OnInit interface to use this hook. 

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

  
### ngOnDestroy
OnDestroy will be called once just before the component is removed from the DOM

### ngOnChanges

OnChanges will be called once before OnInit and will be called whenever the data-bound input property changes. Data bound is not the normal input in the same component. It should be something coming outside of that component through @Input decorator.

### ngDoCheck
DoCheck will be invoked when the change detector of the given component is invoked. It is called immidiately after ngOnChanges() on every change detection run and immidiately after ngOnInit() on the first run.

**N.B :** In development mode, change detection run twice and so we can see DoCheck is called one more time in each component

![image](https://github.com/Siam777/angular-lifecycle/assets/48563560/227bcf13-d0e8-4092-9614-3a4f0b341ab2)

### ngAfterContentInit
ngAfterContentInit will be called only once after the first DoCheck.

### ngAfterContentChecked
ngAfterContentChecked will be called after ngAfterContentInit() and every subsequent ngDoCheck.

### ngAfterViewInit
ngAfterViewInit will be called Once after after the first ngAfterContentChecked.

### ngAfterViewChecked
ngAfterViewChecked will be called after ngAfterViewInit and after every subsequent ngAfterContentChecked



