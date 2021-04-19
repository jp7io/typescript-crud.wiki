# Interfaces

#### Schema

<img src="images/04-Interfaces-Schema.png" width="50%" alt="Schema">

#### Create entities interfaces

```bash
code ./src/interfaces/RecordEntities.ts
```

```ts
export interface Record {
  id?: number;
}

export interface Article extends Record {
  id?: number;
  title: string;
  text: string;
  author?: Author | null;
}

export interface Author extends Record {
  id?: number;
  name: string;
  articles?: Article[];
}
```

#### Commit

```bash
git add .
git commit -m "Interfaces"
```

#### Next step: [Fetching](05-Fetching)
