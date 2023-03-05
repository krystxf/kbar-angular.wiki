[show type in code](https://github.com/krystxf/kbar-angular/blob/main/projects/kbar-angular/src/lib/types/actions.ts)

```ts
type Action = {
  id: string;
  name: string;
  keywords?: string[]; 
  icon?: any | undefined | null;
  subtitle?: string | undefined | null;
  perform?: (event: Event) => void | undefined | null;
  closeOnSelect?: boolean | undefined | null;
  parent?: string | undefined | null;
  group?: string | undefined | null;
};
```

todo: explanation
### Keywords:
### Subtitle:
### Perform:
### Parent:
### Group: