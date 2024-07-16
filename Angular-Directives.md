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

## ngIF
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


