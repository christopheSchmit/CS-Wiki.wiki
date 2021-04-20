## Add a module

ng g module features/profiles 

## Add component to module

ng g component features/profiles/profiles-layout --module features/profiles
ng g component features/profiles/components/profile --module features/profiles


## Install packages

npm install @angular/material@8.2.2 --legacy-peer-deps --save
ng add @angular/material

npm install node-sass@5.0.0 --save
npm install @angular/flex-layout@8.0.0-beta.26 --save


npm install @ngx-translate/core @ngx-translate/http-loader rxjs --save

app.module.ts ->

// import ngx-translate and the http loader
import {TranslateLoader, TranslateModule} from '@ngx-translate/core';
import {TranslateHttpLoader} from '@ngx-translate/http-loader';
import {HttpClient, HttpClientModule} from '@angular/common/http';


## Miscellaneous

Filter result from observable

`this._assetService.listAssets().pipe(
    map((assets: Asset[]) => (assets || []).filter(asset => asset.type === [TON_TYPE]))
).subscribe(assets => {})`