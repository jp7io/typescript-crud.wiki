# Fetch Callback

#### Components

<img src="images/09-Fetch-Callback-Components.png" width="50%" alt="Components">

#### Add setVersion to RecordIndex

```bash
code ./src/pages/Record/index.tsx
```

```tsx
...

export const RecordIndex = <...>(...) => {
  ...
  const { ..., setVersion } = useFetch<T>(...);

  const callback = () => {
    setVersion(+new Date());
    setActiveRecord(emptyRecord);
  };

  return (
    <div className="page">
      <div className="content">
        ...
        <RecordMutations<T>
          ...
          callback={callback}
        />
      </div>
    </div>
  );
};
```

#### Add callback to RecordMutationsProps

```bash
code ./src/interfaces/PagesProps.ts
```

```ts
export interface RecordMutationsProps<T> {
  ...
  callback: Function;
}
```

#### Add callback to RecordMutations

```bash
code ./src/pages/Record/Mutations.tsx
```

```tsx
...

export const RecordMutations = <T extends Record>({
  ...
  callback,
}: RecordMutationsProps<T>) => {
  const { ... } = useMutation<T>(apiPath, callback);

  return (
    ...
  );
};
```

#### Add callback to mutationsHook

```bash
code ./src/hooks/useMutation.ts
```

```ts
....

export const useMutation = <T extends Record>(
  ...,
  callback?: Function
) => {
  ...

  const wrap = (fn: Function) => {
    return async (record?: T) => {
      fn(record).then(() => {
        if (callback) {
          callback();
        }
      });
    };
  };

  const create: Action<T> = wrap(async (record: T) => {
    await axios.post(url, record);
  });

  const update: Action<T> = wrap(async (record: T) => {
    await axios.put(`${url}/${record.id}`, record);
  });

  const remove: Action<T> = wrap(async (record: T) => {
    await axios.delete(`${url}/${record.id}`);
  });

  return {
    ...
  };
};
```

#### Add setVersion to useFetch

```bash
code ./src/hooks/useFetch.ts
```

```ts
...

export const useFetch = <...>(...) => {
  ...
  const [version, setVersion] = useState(+new Date());

  ...

  useEffect(() => {
    ...
  }, [..., version]);
  return { ..., setVersion };
};

```

#### Result

<img src="images/09-Fetch-Callback-Result.png" width="50%" alt="Result">

#### Commit

```bash
git add .
git commit -m "Fetch Callback"
```

#### Next step: [Fetch Status](10-Fetch-Status)
