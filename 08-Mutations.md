# Mutations (Create, Update, Remove)

#### Components

<img src="images/08-Mutations-Components.png" width="50%" alt="Components">

#### Pass apiPath to RecordMutations in RecordIndex

```bash
code ./src/pages/Record/index.tsx
```

```tsx
...

export const RecordIndex = <...>(...) => {
  ...

  return (
    <div className="page">
      <div className="content">
        ...
        <RecordMutations<T>
          ...
          apiPath={apiPath}
        />
      </div>
    </div>
  );
};
```

#### Add apiPath to RecordMutationsProps

```bash
code ./src/interfaces/PagesProps.ts
```

```ts
export interface RecordMutationsProps<T> {
  ...
  apiPath: string;
}
```

#### Add apiPath and actions to RecordMutations

```bash
code ./src/pages/Record/Mutations.tsx
```

```tsx
...
import { useMutation } from '../../hooks/useMutation';

export const RecordMutations = <T extends Record>({
  ...
  apiPath,
}: RecordMutationsProps<T>) => {
  const { create, update, remove } = useMutation<T>(apiPath);

  return (
    <div className="mutations">
      {activeRecord.id ? (
        <RecordEdit<T>
          ...
          update={update}
          remove={remove}
        />
      ) : (
        <RecordNew<T>
          ...
          create={create}
        />
      )}
    </div>
  );
};
```

#### Add actions to RecordNewProps, RecordEditProps and RecordFormProps

```bash
code ./src/interfaces/PagesProps.ts
```

```ts
import { Action } from '../hooks/useMutation';

...

export interface RecordNewProps<T> {
  ...
  create: Action<T>;
}

export interface RecordEditProps<T> {
  ...
  update: Action<T>;
  remove: Action<T>;
}

export interface RecordFormProps<T> {
  ...
  submitAction: Action<T>;
}

...
```

#### Add create action to RecordNew

```bash
code ./src/pages/Record/New.tsx
```

```tsx
...

export const RecordNew = <T extends Record>({
  ...
  create,
}: RecordNewProps<T>) => {
  return (
    ...
      <RecordForm
        ...
        submitAction={create}
      />
    ...
  );
};
```

#### Add updade and remove to RecordEdit

```bash
code ./src/pages/Record/Edit.tsx
```

```tsx
...

export const RecordEdit = <T extends Record>({
  ...
  update,
  remove,
}: RecordNewProps<T>) => {
  return (
    <div className="edit">
      <button className="bt-remove" onClick={() => remove(activeRecord)}>
        Remove
      </button>
      <h2>Edit</h2>
      <RecordForm
        ...
        submitAction={update}
      />
    </div>
  );
};
```

#### Add submitAction to RecordForm

```bash
code ./src/pages/Record/Form.tsx
```

```tsx
...

export const RecordForm = <T extends Record>({
  ...
  submitAction,
}: RecordFormProps<T>) => {
  const { ... , handleSubmit } = useForm<T>(
    ...
    submitAction
  );

  ...

  return (
    <div>
      <form onSubmit={handleSubmit}>
        ...
      </form>
    </div>
  );
};
```

#### Add handleSubmit to useForm hook

```bash
code ./src/hooks/useForm.ts
```

```ts
...
import { Action } from './useMutation';

...

export const useForm = <T>(..., handleAction: Action<T>) => {
  ...

  const handleSubmit = (event: React.FormEvent<HTMLFormElement>): void => {
    event.preventDefault();
    handleAction(formState);
  };

  return { ..., handleSubmit };
};

```

#### Create useMutation Hook

```bash
code ./src/hooks/useMutation.ts
```

```ts
import axios from 'axios';
import { Record } from '../interfaces/RecordEntities';

export type Action<T> = (record: T) => Promise<void>;

export const useMutation = <T extends Record>(path: string) => {
  const url = `${process.env.REACT_APP_API}/${path}`;

  const create: Action<T> = async (record: T) => {
    await axios.post(url, record);
  };

  const update: Action<T> = async (record: T) => {
    await axios.put(`${url}/${record.id}`, record);
  };

  const remove: Action<T> = async (record: T) => {
    await axios.delete(`${url}/${record.id}`);
  };

  return {
    create,
    update,
    remove,
  };
};
```

#### Result

<img src="images/08-Mutations-Result.png" width="50%" alt="Result">

#### Commit

```bash
git add .
git commit -m "Mutations"
```

#### Next step: [Fetch Callback](09-Fetch-Callback)
