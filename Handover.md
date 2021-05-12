# Capture Lite

## Environment

- Node 14+
- NPM 7+ ([for stable peer dependencies](https://github.blog/2021-02-02-npm-7-is-now-generally-available/#peer-dependencies))
- Visual Studio Code

## Setup

See [Getting Started](https://github.com/numbersprotocol/capture-lite#getting-started) in the README.

## Project Structure

- Group codes by feature instead of category.
- If the codes is required by single feature, put it in `src/features`.
- If the codes is shared by multiple features and use Angular Dependency Injection, put it in `src/shared` and import the codes, such as `NgModule` or `NgComponent`, in `SharedModule` in `src/shared/shared.module.ts`.
- If the codes is shared by multiple features but does not use Angular Dependency Injection, put it in `src/utils`.

## Routing

- Routing can be easily found and verified in `*-routing-module.ts` files.
- If a route is shared between features, place the page into `src/shared`.

## Dependencies Update Strategy

- Update Ionic to the latest version if compatible with the following:
  - `@angular/*`
  - `rxjs`
  - `typescript`
  - `capacitor/*`
- Manually bump dependencies instead of automatically merge via `.github/dependabot.yml`.
- Make sure no deprecation warning when updating dependencies, including `devDependencies`, such as `karma*`.
- Prefer dependencies supporting ESM or Angular compiler will yell at you.

## Dependencies You Should Aware

- Use `ngx-formly` to build complex forms rather than build forms manually.
- Use `lodash-es` instead of `lodash` for tree-shaking.
- [`protractor` will be deprecated](https://github.com/angular/protractor/issues/5502).

## Polyfills

- Do __not__ auto format or rearrange `src/polyfills.ts`! If the import order has changed, you will get some zone.js errors without any helpful error messages.
- TypeScript does not have any built-in polyfill. If you need polyfills, install them manually. See [docs from Angular](https://angular.io/guide/browser-support#polyfills) for more details.

## UI Components

- Prefer Ionic Component to Angular Material Component. See [this discussion for details](https://app.slack.com/client/T046C6K3A/C3CHPJTS4).

## Angular Component Lifecycle

Avoid using any Angular lifecycle hook, including `OnInit`, `AfterViewInit` and `OnDestroy`.

### Replace `OnInit`

Use RxJS observable and setter to initialize the parameter you need lazily.

Bad:

```ts
class MyComponent implements OnInit {

  /**
   * undefined at the beginning, need to be careful when use it anywhere.
   */
  @Input()
  myVar: number;

  private readonly myInvalidVar = this.myVar * 5; // ERROR!

  private myValidVar: number;

  ngOnInit() {
    this.myValidVar = this.myVar // assigned its value after ngOnInit.
  }
}
```

Good:

```ts
class MyComponent implements OnInit {
  private readonly _myVar$ = new ReplaySubject<number>(1);

  @Input()
  set myVar(value: undefined | number) {
    if (value) this._myVar$.next(value);
  }

  // Okay to use this._myVar anywhere.
  private readonly myValidVar$ = this._myVar$.pipe(map(v => v * 5));
}
```

### Replace `AfterViewInit`

Bad:

```ts
class MyComponent implements AfterViewInit {

  /**
   * undefined at the beginning, need to be careful when use it anywhere.
   */
  @ViewChild('myInput')
  inputElement: ElementRef<HTMLInputElement>;

  constructor() {
    this.inputElement.nativeElement.click(); // ERROR!
  }

  ngAfterViewInit() {
    this.inputElement.nativeElement.click(); // Might still cause error as the input element might not be rendered due to ngIf === false.
  }
}
```

Good:

```ts
@UntilDestroy()
class MyComponent implements OnInit {
  private readonly _inputElement$ = new ReplaySubject<HTMLInputElement>(1);

  @Input()
  set inputElement(value: undefined | ElementRef<HTMLInputElement>) {
    if (value) this._inputElement$.next(value.nativeElement);
  }

  // Okay to use this._inputElement anywhere.
  constructor() {
    this._inputElement$.pipe(
      tap(v => v.click()),
      untilDestroy(this)
    ).subscribe()
  }
}
```

### Replace `OnDestroy`

- We use [`@ngneat/until-destroy`](https://github.com/ngneat/until-destroy) to cancel RxJS observable subscription automatically on ng destroy.
- Use `finalize` from RxJS operators or `finalizeLast` in `src/utils` to clean up resources on destroy.

## Error Report

Error report has been removed for [the discussion on Slack](https://dt42-numbers.slack.com/archives/C3CHPJTS4/p1619762903014200). To easily recover it, revert this commit: 686d67e22d220b90202b337ce3c2b4706e553bb5.

## Data

- Database is manually crafted, which contains lots of potential bugs, including the race condition and empty writing happened during the Capture rebuilding hackathon.
- The data bridge between native and Ionic can only contain string. Thus, it is easy to cause memory overflow if the string is too large. This will make the app hard to maintain and debug as you need to add rediculously amount of if-else statement to avoid such problems by checking the environment (Android/iOS/web) and source (jpeg/png/gif/mp4/mov) in different I/O paths (read/write/read thumbnail/write thumbnail/create thumbnail). Sadly, Most of the project handling I/O in Capacitor and Ionic-Native is poorly maintained, including the official one. IMHO, this drawback defeats the benefits of hybrid app, especailly we are building an app focusing on multimedia assets.
