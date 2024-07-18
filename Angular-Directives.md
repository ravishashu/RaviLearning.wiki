## ngIF
Ngif example
```HTML
<button (click)="showdiv = ! showdiv">Show</button>
    <br/>
<div *ngIf="showdiv" > Show this div</div>
```
**Angular 17**
```HTML
<button (click)="showdiv = ! showdiv">Show</button>
    <br/>
@if (showdiv) {
    <div> show data</div>
}
@else {
    <div>Dont show</div>
}
```

## ngFor
```TS
export class AppComponent {
title = 'a17';

Emp=[
      {id:1, Name:'A'},
      {id:2, Name:'B'},
      {id:3, Name:'C'},
      {id:4, Name:'D'},
      {id:5, Name:'E'}
    ]
}
```
HTML
``` HTML
<div *ngFor="let item of Emp">
  <ul>
    <li>{{item.id}} : {{item.Name}}</li>
  </ul>
</div>
```
**Angular 17 @For**
```TS
interface employee
{
  id: number,
  name: string,
  role: string
}

export class AppComponent {
title = 'a17';

employees =signal<employee[]>
  ([
      {id:1, name : 'A', role: 'r1' },
      {id:2, name : 'B', role: 'r2' },
      {id:3, name : 'C', role: 'r3' },
      {id:4, name : 'D', role: 'r4' },
      {id:5, name : 'E', role: 'r5' },
      {id:6, name : 'F', role: 'r6' },
      {id:7, name : 'G', role: 'r7' },
  ]);
}
```
HTML

```html

<ul>
    @for (item of employees(); track item.id) {
        <li>{{item.id}} : {{item.name}} : {{item.role}}</li>
    } 
@empty {
        <div>Empty</div>
    }
</ul>

```

## ngSwitch
```TS
export class AppComponent {
age: number =0 ;
canVote: boolean = true;
checkAge() {
if(this.age< 18)
  this.canVote = false ;
else
this.canVote = true;
}
title = 'a17';

}
```
HTML
```html
<label>Enter age : </label> <input type="text" (input)="checkAge()" [(ngModel)]="age"/>
<div [ngSwitch]="canVote">
<p *ngSwitchCase="true">
    you can vote
</p>
<p *ngSwitchCase="false">
    you can not vote
</p>
<p *ngSwitchDefault>
invalid
</p>
</div>
```
Angular 17 @Switch
``` HTML
<label>Enter age : </label> <input type="text" (input)="checkAge()" [(ngModel)]="age"/>

@switch (canVote) {
    @case (true) {
     <div>you can vote</div>
    }
    @case (false) {
        <div>you can not vote</div>
    }
    @default() {
        <div>check input</div>
    }
    
}
```

## NgClass
```css
.lightMode{
  background-color: #f5f5f5;
  color: #000;
}
.darkMode{
  background-color: #2b2b2b;
  color: #fff;
}
```

**Html**
```html
<button (click)="toggleMode()"> Toggle</button>
<div class="someCss" [ngClass]="colorMode">
<p>
  This is a test paragragh 1
</p>
</div>
<br/>
<div class="someCss" [ngClass]="colorMode">
<p>
  This is a test paragragh 2
</p>
</div>
```

**TS**
```TS
export class AppComponent  {
  name = 'Angular ' + VERSION.major;
  
  colorMode = 'lightMode';

  toggleMode(){
    if(this.colorMode === 'lightMode'){
      this.colorMode = 'darkMode';
    }else{
      this.colorMode = 'lightMode';
    }
  }


}
```



