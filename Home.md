                                                     Redux :State management tool   
Redux:
 Redux is a state management tool and main  idea is to store every piece of data in centralized container and change it only using set of predefined actions (something like dispatching an event). This way data flows in only one direction and chances of breaking something are reduced.
Why Redux and when to use Redux:
           1.One component need to access the data from another component and components are not in parent -child relationships.
           2.Data needs to be in sync across various views.
           3.Independent copies of the same date in multiples place.
            4.Multiple view that need to work with same data and be sync
           5.Data can be updated by multiple users.
           6.Redus is very useful when application is very complex and large .
Three principles of redux:
              Redux has three principles
1.	Single source of data
                         The state of whole application is store in a single object.
2.	State is readonly.
                         The only way to change the state is to emit an action
                3.    Changes are made with pure functions 
                          To specify how the state tree is transformed by actions,you write pure reducers.
   Redux key Ideas and main components(Store,Action and reducers):
                    The keys ideas of redux are 
•	 All of your application’s data is in a single data structure called the state which is held in the store
•	Your app reads the state from this store
•	This store is never mutated directly
•	User interaction (and other code) fires actions which describe what happened
•	A new state is created by combining he old state and the action by a function called the Reducer.

      Redux implementation for Angular Application:
             We can implement redux in angular application by using the below different ways
                     1.Ngrx/store
                      2.ng2-redux or @angular-redux/store
           In this documents we will see how to use ngrx/store package to implement redux in Todlist (add,delete and read list of data)angular application
                Step 1:
first create an Angular application by using the command line tool called angular-cli.Go to command line and say ng new applicationName
                Step 2:
Install @ngrx/store by using npm or yarn tool
               npm install @ngrx/store –save 
               Step 3:
Create a models folder inside the app folder and create a file called tutorial.model.ts file.
            export interface Tutorial{
    name:string;
    author:string;
    description:string;
    url:string;
}
}
          
               Step 4:
Create a folder called actions inside  app folder and create a file called tutorial.action.ts and import Action class from ‘@ngrx/store’ package and see the below code for tutorial.action.ts file.Basically this file contains the action list which is going implements like Read ,create and remove list of items.
                             //section 1 
import {Action}  from '@ngrx/store'
import {Tutorial} from '../models/tutorial.model'

//section 2

export const ADD_TUTORIAL='[TUTORIAL] Add';
export const REMOVE_TUTORIAL='[TUTORIAL] Remove';

export class AddTutorial implements Action{
    readonly type=ADD_TUTORIAL;
    constructor(public payload:Tutorial){

    }
}
export class RemoveTutorial implements Action{
    readonly type=REMOVE_TUTORIAL;
    constructor(public payload:number){

    }
}

export type Actions=AddTutorial | RemoveTutorial
    
   Step 5:
Create a folder called reducers inside app folder and create a file tutorial.reducer.ts .
            Basically this reducer file contains the initial state of the value which will display during load times and job of reducers file is take the incoming action and decide what to do and it has the previous state and given new state based on action.
    See the below code for tutorial.reducer.ts file
         import {Action}  from '@ngrx/store'
import {Tutorial} from '../models/tutorial.model'
import * as TutorialActions from '../actions/tutorial.action'

const initialState :Tutorial={
    name:"Angular 5 tutorial",
    author:"Pratap jena",
    description:"Angular 5 with redux",
    url:"http:angular.io.com"
}
export function reducer(state:Tutorial[]=[initialState],action:TutorialActions.Actions){
    console.log(state)
    switch(action.type){
        case TutorialActions.ADD_TUTORIAL:
          return [...state,action.payload]
        case TutorialActions.REMOVE_TUTORIAL:
           state.splice(action.payload,1)
           return state;  
        default:
        return  state;  
    }
}

                   
      Step 6:
Create a file called app.state .ts file under app folder which is store all the model reference .currently  one model is got added that is tutorial and if we have few other models that also get add.
                          See the below code for app.state.ts file
                            import {Tutorial} from './models/tutorial.model'
//import { } from 

export interface AppState{
    readonly tutorial:Tutorial[]
}
 Steps 7:
Configure store in app.module.ts file and first we have to import storemodule from ‘@ngrx/store’ and update in @ngModel decorator and see the below code for app.module.ts file
                    import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import {FormsModule} from '@angular/forms'
import {StoreModule} from '@ngrx/store'
import {reducer} from './reducers/tutorial.reducer'

import { AppComponent } from './app.component';
import {CreateComponent} from './create/create.component'
import {ReadComponent} from './read/read.component'

@NgModule({
  declarations: [
    AppComponent,CreateComponent,ReadComponent
  ],
  imports: [
    BrowserModule,
    FormsModule,
    StoreModule.forRoot({
      tutorial:reducer
    })
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }

        Step 8: 
Create two component one for read the list of items and another for create a new list .Please have a look the file for readComponent.ts and createCompoent.ts 
readCompoent.ts
                         import { Component, OnInit } from '@angular/core';
import {Observable}  from 'rxjs/Observable'
import {Store}  from '@ngrx/store';
import {Tutorial} from '../models/tutorial.model';
import {AppState} from '../app.state';

import * as tutorialsActions from '../actions/tutorial.action'

@Component({
  selector: 'app-read',
  templateUrl: './read.component.html',
  styleUrls: ['./read.component.css']
})
export class ReadComponent implements OnInit {
  tutorials:Observable<Tutorial[]>;
  constructor(private store:Store<AppState>) {
    this.tutorials=store.select('tutorial');
   }
  ngOnInit() {
  }
  deleteTutorial(index){
    this.store.dispatch(new tutorialsActions.RemoveTutorial(index));
  }
}


              CreateComponent.ts
                          import { Component, OnInit } from '@angular/core';
import {Store}  from '@ngrx/store';
import {Tutorial} from '../models/tutorial.model';
import {AppState} from '../app.state';
import * as tutorialsActions from '../actions/tutorial.action'

@Component({
  selector: 'app-create',
  templateUrl: './create.component.html',
  styleUrls: ['./create.component.css']
})
export class CreateComponent implements OnInit {
   tutorial={name:"",author:"",description:"",url:""};
   
  constructor(private store:Store<AppState>) {

   }
  add(){
    console.log(this.tutorial)
    this.store.dispatch(new tutorialsActions.AddTutorial({name:this.tutorial.name,author:this.tutorial.author,description:this.tutorial.description,url:this.tutorial.url}))
    this.tutorial={name:"",author:"",description:"",url:""};
  }
  ngOnInit() {
  }

}


         Step9:
                        create read.component.html and create.compoent.html template and bind the     data
                  <div style="background-color:#5DBCD2">
<h1 style="text-align: center">Redux (State Management tool) in Angular 5</h1>
</div>
<div style="margin-top:10px"></div>
<table class="table table-bordered table-striped">
  <thead>
    <th>Name</th>
    <th>Description</th>
    <th>Author</th>
    <th>URL</th>
    <th></th>
  </thead>
  <tbody>
    <tr *ngFor="let tuto of tutorials | async ;let i=index">
      <td>{{tuto.name}}</td>
      <td>{{tuto.description}}</td>
      <td>{{tuto.author}}</td>
      <td><a>{{tuto.url}}</a></td>
      <td><button (click)="deleteTutorial(i)" class="btn btn-primary">DELETE</button></td>
    </tr>
  </tbody>
</table>
     Create.compoent.html 
                    <div>
  <form>
    <div class="form-group" >
      <label for="tutorialName">Name</label>
      <input type="text"  name="tutorialName" [(ngModel)]="tutorial.name" class="form-control col-sm-4"/>
    </div>
    <div class="form-group">
      <label for="description">Description</label>
      <textarea  name="description" [(ngModel)]="tutorial.description" class="form-control col-sm-4"></textarea>
    </div>
    <div class="form-group">
      <label for="author">Author</label>
      <input type="text" name="author" [(ngModel)]="tutorial.author" class="form-control col-sm-4"/>
    </div>
    <div class="form-group">
      <label for="url">URL</label>
      <input type="text" name="url" [(ngModel)]="tutorial.url" class="form-control col-sm-4"/>
    </div>

    <button class="btn btn-primary" (click)="add()">ADD</button>
    <input type="reset" class="btn btn-default" value="Reset"/>
  </form>
</div>


              Step 10: 
                         file for app.component.html is the root component

             	                 <!--The content below is only a placeholder and can be replaced.-->
<div class="container-fluid">
<app-read></app-read>
<app-create></app-create>
</div>
	

     Step 10:
Finall we have run the application by using the command ng serve and run the application default port 4200
                        Go the chrome browser and enter the url http://localhost:4200 and we will get following screen print 

                       
