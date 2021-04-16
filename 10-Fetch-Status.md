# Fetch Status

#### Components

<img src="images/10-Fetch-Status-Components.png" width="50%" alt="Components">

#### Add loading and error to RecordIndex

```bash
code ./src/pages/Record/index.tsx
```

```tsx
...

export const RecordIndex = <...>(...) => {
  ...
  const { ..., loading, error } = useFetch<T>(...);

  ...

  return (
    <div className="page">
      <div className="content">
        <RecordList<T>
          ...
          loading={loading}
          error={error}
        />
        ...
      </div>
    </div>
  );
};
```

#### Add loading and error to RecordListProps

```bash
code ./src/interfaces/PagesProps.ts
```

```ts
import { AxiosError } from 'axios';

...

export interface RecordListProps<T> {
  ...
  loading: boolean;
  error?: AxiosError;
}
```

#### Add loading and error to RecordList

```bash
code ./src/pages/Record/List.tsx
```

```tsx
...
import { Status } from '../../components/Status';
import { RecordError } from '../../components/RecordError';

export const RecordList = <...>({
  ...
  loading,
  error,
}: RecordListProps<T>) => {

  return (
    <div className="list">
      {error && <RecordError error={error} />}
      <div>
        ...
      </div>
      {loading && <Status text="Loading..." />}
    </div>
  );
};
```

#### Create Status

```bash
code ./src/components/Status.tsx
```

```tsx
interface IProps {
  text: string;
}

export const Status: React.FC<IProps> = ({ text }: IProps) => {
  return (
    <div>
      <div className="status">
        <span className="status-text">{text}</span>
      </div>
    </div>
  );
};
```

#### Create RecordError

```bash
code ./src/components/RecordError.tsx
```

```tsx
import { AxiosError } from 'axios';
import { ValidationError } from 'class-validator';

interface IProps {
  error: AxiosError;
}

export const RecordError: React.FC<IProps> = ({ error }: IProps) => {
  const validationErrors = error?.response?.data
    ?.validation as ValidationError[];

  return (
    <div className="error">
      <div>
        <b>Message:</b> {error.message}
      </div>
      <div>
        <b>URL:</b> {error.config.url}
      </div>
      {error.response?.data.message && (
        <div>
          <b>Details:</b> {error.response?.data.message}
        </div>
      )}
      {validationErrors &&
        validationErrors.map((error, errorKey) => (
          <ul key={errorKey}>
            {error.constraints &&
              Object.values(
                error.constraints
              ).map((constraint, constraintKey) => (
                <li key={constraintKey}>{constraint}</li>
              ))}
          </ul>
        ))}
    </div>
  );
};
```

#### Add loading and error to useFetch hook

```bash
code ./src/hooks/useFetch.ts
```

```ts
import ..., { AxiosError } from 'axios';
...

export const useFetch = <...>(...) => {
  ...
  const [loading, setLoading] = useState<boolean>(false);
  const [error, setError] = useState<AxiosError>();

  ...

  useEffect(() => {
    const callFetchFunction = async () => {
      setLoading(true);
      try {
        const res = await axios.get<T[]>(url, { params: options });
        setRecords(res.data);
      } catch (e) {
        setError(e as AxiosError);
      }
      setLoading(false);
    };
    callFetchFunction();
  }, [url, options, version]);

  return { ..., loading, error };
};
```

#### Result

<img src="images/10-Fetch-Status-Result.png" width="50%" alt="Result">

#### Commit

```bash
git add .
git commit -m "Fetch Status"
```

#### Next step: [Mutation Status](11-Mutation-Status)
