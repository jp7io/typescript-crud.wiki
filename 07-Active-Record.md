# Active Record

#### Components

<img src="images/07-Active-Record-Components.png" width="50%" alt="Components">

#### Add activeRecord to RecordIndex

```bash
code ./src/pages/Record/index.tsx
```

```tsx
import { useState } from 'react';
...

export const RecordIndex = <T extends Record>({
  ...
}: RecordIndexProps<T>) => {
  const [activeRecord, setActiveRecord] = useState<T>(emptyRecord);
  const { ... } = useFetch<T>(...);

  ...

  return (
    <div className="page">
      <div className="content">
        <RecordList<T>
          ...
          emptyRecord={emptyRecord}
          activeRecord={activeRecord}
          setActiveRecord={setActiveRecord}
        />
        <RecordMutations<T>
          ...
          activeRecord={activeRecord}
        />
      </div>
    </div>
  );
};
```

#### Add activeRecord to RecordListProps

```bash
code ./src/interfaces/PagesProps.ts
```

```ts
...

export interface RecordListProps<T> {
  ...
  emptyRecord: T;
  activeRecord: T;
  setActiveRecord: Function;
}

...
```

#### Add activeRecord to RecordList

```bash
code ./src/pages/Record/List.tsx
```

```tsx
...

export const RecordList = <T extends Record>({
  ...
  emptyRecord,
  activeRecord,
  setActiveRecord,
}: RecordListProps<T>) => {
  ...

  return (
    <div className="list">
      <h2>{page}</h2>
      <button className="bt-new" onClick={() => setActiveRecord(emptyRecord)}>
        New
      </button>
      <ul>
        {records.map((record) => (
          <li
            key={record.id}
            className={record.id === activeRecord?.id ? 'active' : ''}
            onClick={() => setActiveRecord(record)}
          >
            <ListItem record={record} />
          </li>
        ))}
      </ul>
    </div>
  );
};
```

#### Add RecordEdit and activeRecord to RecordMutations

```bash
code ./src/pages/Record/Mutations.tsx
```

```tsx
...
import { RecordEdit } from './Edit';

export const RecordMutations = <...>(...) => {
  return (
    <div className="mutations">
      {activeRecord.id ? (
        <RecordEdit<T> FormFields={FormFields} activeRecord={activeRecord} />
      ) : (
        <RecordNew<T> FormFields={FormFields} activeRecord={activeRecord} />
      )}
    </div>
  );
};
```

#### Specify RecordEditProps

```bash
code ./src/interfaces/PagesProps.ts
```

```ts
...

export interface RecordEditProps<T> {
  FormFields: React.FC<FormFieldsProps<T>>;
  activeRecord: T;
}

...
```

#### Create RecordEdit

```bash
code ./src/pages/Record/Edit.tsx
```

```tsx
import { Record } from '../../interfaces/RecordEntities';
import { RecordEditProps } from '../../interfaces/PagesProps';
import { RecordForm } from './Form';

export const RecordEdit = <T extends Record>({
  FormFields,
  activeRecord,
}: RecordEditProps<T>) => {
  return (
    <div className="edit">
      <h2>Edit</h2>
      <RecordForm FormFields={FormFields} activeRecord={activeRecord} />
    </div>
  );
};
```

#### Add emptyRecord and record to RecordForm

```bash
code ./src/pages/Record/Form.tsx
```

```tsx
import { useEffect } from 'react';
...

export const RecordForm = <...>(...) => {
  const { formState, setFormState, handleChange } = useForm<T>(activeRecord);

  useEffect(() => {
    if (activeRecord) {
      setFormState(activeRecord);
    }
  }, [setFormState, activeRecord]);

  ...
};
```

#### Result

<img src="images/07-Active-Record-Result.png" width="50%" alt="Result">

#### Commit

```bash
git add .
git commit -m "Active Record"
```

#### Next step: [Mutations](08-Mutations)
