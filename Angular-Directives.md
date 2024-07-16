## ngIF
Ngif example
```HTML
<button (click)="showdiv = ! showdiv">Show</button>
    <br/>
<div *ngIf="showdiv" > Show this div</div>
```
Angular 17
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
