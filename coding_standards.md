# Coding Standards — onecx-announcement-ui

In this project, the main business topic is announcement management.

## Architecture

```text
src/app/
  app.module.ts                         # Application module
  app.component.ts                      # Root component
  app-entrypoint.component.ts           # Standalone entrypoint
  onecx-announcement-remote.module.ts   # Module Federation remote bootstrap
  announcement/
    announcement.module.ts              # Feature module and routes
    announcement-search/                # Search page and criteria component
    announcement-detail/               # Create/copy/edit/view dialog
    announcement-delete/               # Delete confirmation dialog
    announcement-enum-translation.ts   # Announcement enum translation helpers
  remotes/
    announcement-banner/               # Topbar/banner remote component
    announcement-list-active/          # Active announcements remote list
  shared/
    generated/                         # ⚠️ Auto-generated API layer; do not edit
    label.resolver.ts                  # Route breadcrumb resolver
    utils.ts                           # Shared utility object
src/assets/
  api/                                 # OpenAPI definition used by apigen
  i18n/                                # Translation resources
src/environments/
```

## Generated API layer

The contents of `src/app/shared/generated/` are generated from `src/assets/api/openapi-bff.yaml`. Do not edit generated files directly. Change the API specification or generation configuration, then run `npm run apigen`.

## Code style

The project uses Prettier and ESLint with the flat config in `eslint.config.mjs`.

- Component selectors use the `app-` prefix and kebab-case.
- Directive selectors use the `app` prefix and camelCase.
- Standalone components are used for application components.
- `ChangeDetectionStrategy.OnPush` is mandatory for components.
- Dependency injection uses `inject()` for regular components.
- `@typescript-eslint/no-explicit-any` is disabled, but prefer precise types or narrow interfaces where practical.
- English is used for comments, documentation and test names.

### Import order

Keep imports in this order:

1. Angular
2. RxJS interop
3. RxJS
4. Third-party packages
5. OneCX packages
6. Local application imports

Separate every section with a blank line. Combine imports from the same module and keep names alphabetically ordered.

## HTML and accessibility

Every interactive element, including `p-button`, `input`, links and controls, must have an `id`, `[ariaLabel]` and `[pTooltip]` where applicable.

Announcement element IDs use the `am_` prefix. Follow the existing structure:

- search: `am_search_<area>`
- detail: `am_detail_<area>`
- delete: `am_delete_<area>`
- banner: `am_announcement_banner_<area>`
- active list: `am_list_active_<area>`
- calculated row values: `[id]="'am_list_active_data_row_' + $index + '_title'"`

```html
<p-button
  id="am_detail_action_save"
  [ariaLabel]="'ACTIONS.SAVE' | translate"
  [pTooltip]="'ACTIONS.SAVE' | translate"
  (onClick)="save()"
/>
```

Do not hard-code user-visible text. Use i18n keys and the portal translation pipeline.

## Angular patterns

- Use `@if`, `@for` and `@switch` in templates.
- Do not add `NgIf`, `NgForOf`, `NgSwitch`, `CommonModule` or `BrowserModule` when a standalone component can use Angular control flow or a specific pipe/import.
- Bind signal values directly, for example `[prop]="visible()"`.
- Convert observables to signals with `toSignal()` where template binding benefits from signals.
- Writable state is `signal<T>(...)` and derived state is `computed(...)`; mark both `readonly`.
- `computed()` must stay pure and must not write signals or access the DOM.
- Use `takeUntilDestroyed(this.destroyRef)` or Angular-native cleanup for subscriptions.
- Single-emission HTTP calls may use `.subscribe()`; cancellable HTTP pipelines use `Subject` plus `switchMap`.
- Use `Subject` for internal event streams. `EventEmitter` is reserved for `@Output()` or an external OneCX API contract.

### Existing API compatibility

The existing announcement components still use `@Input()`, `@Output()` and `@ViewChild()` decorators. Match the style of the file being changed until a dedicated signals migration is requested.

Remote components and dialog implementations keep decorators when required by `ocxRemoteComponent`, `ocxRemoteWebcomponent` or the OneCX dialog protocol.

## Shared utility object

Do not introduce standalone exported utility functions when an existing utility method should be spyable in Jasmine. Shared utility functions live in `src/app/shared/utils.ts` as members of `Utils`.

```typescript
// ✅ spyable
export const Utils = {
  limitText(text: string | undefined, limit: number): string {
    return text?.slice(0, limit) ?? ''
  }
}

// ❌ not suitable for existing Jasmine spy patterns
export function limitText(text: string | undefined, limit: number): string {
  return text?.slice(0, limit) ?? ''
}
```

## Error handling

Use a single `exceptionKey` property for user-visible HTTP errors and map HTTP status codes through `Utils.mapping_error_status()`.

```typescript
public exceptionKey: string | undefined = undefined

catchError((err) => {
  this.exceptionKey = 'EXCEPTIONS.HTTP_STATUS_' + Utils.mapping_error_status(err.status) + '.ANNOUNCEMENT'
  console.error('calledMethodName', err)
  return of(undefined)
})
```

Always log the raw error with `console.error('calledMethodName', err)`.

## Data loading

For reloadable lists, use a `BehaviorSubject` for data and a `Subject` or `BehaviorSubject` trigger when appropriate.

```typescript
private readonly dataSubject$ = new BehaviorSubject<RowListGridData[]>([])
public readonly data$ = this.dataSubject$.asObservable()
private readonly loadTrigger$ = new Subject<void>()

constructor() {
  this.loadTrigger$
    .pipe(
      switchMap(() => this.announcementApi.searchAnnouncements({}).pipe(
        map((response) => response.stream ?? []),
        catchError((err) => {
          this.exceptionKey = 'EXCEPTIONS.HTTP_STATUS_' + Utils.mapping_error_status(err.status)
          console.error('loadAnnouncements', err)
          return of([])
        }),
        takeUntilDestroyed(this.destroyRef)
      ))
    )
    .subscribe((items) => this.dataSubject$.next(items))
}
```

## Slot mechanism

Inject `SlotService` and check whether a slot consumer is registered before rendering a slot:

```typescript
private readonly slotService = inject(SlotService)
public pdIsComponentDefined$ = this.slotService.isSomeComponentDefinedForSlot('onecx-product-data')
```

Receive slot data through `EventEmitter` for `ocx-slot [outputs]` integrations. Subscribe with `takeUntilDestroyed(this.destroyRef)`:

```typescript
public pdSlotEmitter = new EventEmitter<Product[]>()

constructor() {
  this.pdSlotEmitter
    .pipe(takeUntilDestroyed(this.destroyRef))
    .subscribe((products) => this.productData$.next(products))
}
```

## Remote components

Components in `src/app/remotes/` implement `ocxRemoteComponent` and `ocxRemoteWebcomponent` and must use `@Input()` for the remote configuration contract:

```typescript
@Input() set ocxRemoteComponentConfig(config: RemoteComponentConfig) {
  this.ocxInitRemoteComponent(config)
}
```

A remote component applies the supplied base URL to API configuration and dispatches the same configuration through `REMOTE_COMPONENT_CONFIG` where required.

Each remote component must include the main entry and optional custom-element bootstrap/harness files appropriate to its OneCX integration.

## OneCX patterns

- Use `PortalMessageService` for user-visible success, warning and error messages.
- Do not import `ToastModule` or place a toast outlet in application templates.
- Use `PortalDialogService` and OneCX dialog interfaces for announcement dialogs.
- Use `providePermissionService()` and OneCX translation testing providers in tests.
- Verify public APIs against the installed `@onecx/*` packages before changing imports or component inputs.

## Testing patterns — Karma + Jasmine

- 100% coverage is required for statements, branches, functions and lines in new or changed code.
- Use `TestBed.createComponent()`; do not use shallow rendering or `NO_ERRORS_SCHEMA`.
- Do not stub templates with `overrideComponent({ set: { template: '' } })`.
- Set signal inputs with `fixture.componentRef.setInput('name', value)` followed by `fixture.detectChanges()`.
- Use Jasmine spies and `jasmine.createSpyObj<ServiceType>()`.
- Reset all spy call counters and reapply default return values in `beforeEach()`.
- Test one behaviour per `it()` block.
- Name tests `should <behaviour> when <condition>`.
- Verify that a public method or signal exists before writing a test for it.
- Use `provideNoopAnimations()` for components that need PrimeNG animations.

### Standard TestBed setup

```typescript
describe('AnnouncementDetailComponent', () => {
  let component: AnnouncementDetailComponent
  let fixture: ComponentFixture<AnnouncementDetailComponent>

  const msgServiceSpy = jasmine.createSpyObj<PortalMessageService>('PortalMessageService', [
    'success',
    'error',
    'warning'
  ])

  function initTestComponent(): void {
    fixture = TestBed.createComponent(AnnouncementDetailComponent)
    component = fixture.componentInstance
    fixture.detectChanges()
  }

  beforeEach(waitForAsync(() => {
    TestBed.configureTestingModule({
      imports: [AnnouncementDetailComponent],
      providers: [
        provideHttpClient(),
        provideHttpClientTesting(),
        providePermissionService(),
        provideNoopAnimations(),
        provideTranslateTestingService({
          de: require('/src/assets/i18n/de.json'),
          en: require('/src/assets/i18n/en.json')
        })
      ]
    })
      .overrideComponent(AnnouncementDetailComponent, {
        add: {
          providers: [{ provide: PortalMessageService, useValue: msgServiceSpy }]
        }
      })
      .compileComponents()
  }))

  beforeEach(() => {
    msgServiceSpy.success.calls.reset()
    msgServiceSpy.error.calls.reset()
    initTestComponent()
  })

  it('should create the component', () => {
    expect(component).toBeTruthy()
  })
})
```

## Component harnesses

Use CDK component harnesses for remote and complex components when available. Search for `*.harness.ts` and use `TestbedHarnessEnvironment.harnessForFixture()` before adding direct DOM queries.
