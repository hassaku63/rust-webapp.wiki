調査時に調べたメモを雑多に残しておく。

自分のコードだけ見ても問題がわからなかったので [sqlx](https://github.com/launchbadge/sqlx) のコードベースから発生エラーの文言を検索しつつ原因特定をしていた

https://docs.rs/sqlx/latest/sqlx/

---

https://github.com/launchbadge/sqlx

もともとのアプリのエラーはこんな感じ。

> running 1 test
> test repositories::todo::test::crud_scenario ... FAILED
> 
> failures:
> 
> ---- repositories::todo::test::crud_scenario stdout ----
> thread 'repositories::todo::test::crud_scenario' panicked at '[update] returned Err: **no column found for name: label_id', src/repositories/todo.rs:381:14**
> note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace

`no column found for name: label_id` とある。これの謎について紐解く

---

`postgresql/` の下の構造を見てみる。

```
# sqlx-core/src/postgresql
$ total 312
-rw-r--r--   1 user group  18993 12 11 01:26 advisory_lock.rs
-rw-r--r--   1 user group   5765 12 11 01:26 arguments.rs
-rw-r--r--   1 user group   1129 12 11 01:26 column.rs
drwxr-xr-x   9 user group    288 12 11 01:26 connection
-rw-r--r--   1 user group  12786 12 11 01:26 copy.rs
-rw-r--r--   1 user group   1090 12 11 01:26 database.rs
-rw-r--r--   1 user group   6346 12 11 01:26 error.rs
drwxr-xr-x   4 user group    128 12 11 01:26 io
-rw-r--r--   1 user group  15829 12 11 01:26 listener.rs
drwxr-xr-x  27 user group    864 12 11 01:26 message
-rw-r--r--   1 user group  10082 12 11 01:26 migrate.rs
-rw-r--r--   1 user group   1919 12 11 01:26 mod.rs
drwxr-xr-x   7 user group    224 12 11 01:26 options
-rw-r--r--   1 user group    712 12 11 01:26 query_result.rs
-rw-r--r--   1 user group   1764 12 11 01:26 row.rs
-rw-r--r--   1 user group   2290 12 11 01:26 statement.rs
drwxr-xr-x   3 user group     96 12 11 01:26 testing
-rw-r--r--   1 user group   1724 12 11 01:26 transaction.rs
-rw-r--r--   1 user group  44825 12 11 01:26 type_info.rs
drwxr-xr-x  30 user group    960 12 11 01:26 types
-rw-r--r--   1 user group   3386 12 11 01:26 value.rs
```

PostgreSQL の `ColumnNotFound` の出現場所を追いかける

```
# cd sqlx-core/src/
$ find ./postgres -name "*.rs" | xargs grep -n -i "ColumnNotFound"
./postgres/statement.rs:56:            .ok_or_else(|| Error::ColumnNotFound((*self).into()))
./postgres/row.rs:48:            .ok_or_else(|| Error::ColumnNotFound((*self).into()))
```

定義場所はいずれも `ColumnIndex` トレイト

```rust
// statement.rs
impl ColumnIndex<PgStatement<'_>> for &'_ str {
	fn index(&self, statement: &PgStatement<'_>) -> Result<usize, Error> {
		statement
			.metadata
			.column_names
			.get(*self)
			.ok_or_else(|| Error::ColumnNotFound((*self).into()))
			.map(|v| *v)
	}
}

// row.rs
impl ColumnIndex<PgRow> for &'_ str {
    fn index(&self, row: &PgRow) -> Result<usize, Error> {
        row.metadata
            .column_names
            .get(*self)
            .ok_or_else(|| Error::ColumnNotFound((*self).into()))
            .map(|v| *v)
    }
}
```

大元の定義？のドキュメントを見る。

https://docs.rs/sqlx/latest/sqlx/trait.ColumnIndex.html

> A type that can be used to index into a [`Row`](https://docs.rs/sqlx/latest/sqlx/trait.Row.html) or [`Statement`](https://docs.rs/sqlx/latest/sqlx/trait.Statement.html).
> 
> The [`get`](https://docs.rs/sqlx/latest/sqlx/trait.Row.html#method.get) and [`try_get`](https://docs.rs/sqlx/latest/sqlx/trait.Row.html#method.try_get) methods of [`Row`](https://docs.rs/sqlx/latest/sqlx/trait.Row.html) accept any type that implements `ColumnIndex`. This trait is implemented for strings which are used to look up a column by name, and for `usize` which is used as a positional index into the row.
> 
> This trait is sealed and cannot be implemented for types outside of SQLx.

`ColumnIndex` を実装する型は、 `Row` か `Statement` のインデックスとして使用できる...とある。
元のエラーである `no column found for name: label_id` で、`label_id` はインデックスではない。なのでここには齟齬が出てそう。

`postgresql/` 配下で `ColumnIndex` を呼び出しているっぽい場所を検索してみる

```
$ find ./postgres -name "*.rs" | xargs grep -n "ColumnIndex" 
./postgres/statement.rs:2:use crate::column::ColumnIndex;
./postgres/statement.rs:50:impl ColumnIndex<PgStatement<'_>> for &'_ str {
./postgres/row.rs:1:use crate::column::ColumnIndex;
./postgres/row.rs:28:        I: ColumnIndex<Self>,
./postgres/row.rs:43:impl ColumnIndex<PgRow> for &'_ str {
```

ドキュメントに戻ると、 Row の `try_get` メソッドを使う場所で今回のエラーは発生しうるとある。検索すると、

```
# cd sqlx-core/src
$ find . -name "*.rs" | xargs grep -n "try_get" | grep -v sqlite | grep -v mssql | grep -v mysql
find . -name "*.rs" | xargs grep -n "try_get" | grep -v sqlite | grep -v mssql | grep -v mysql 
./from_row.rs:11:/// will consist of a sequence of calls to [`Row::try_get`] using the name from each
./from_row.rs:146:///                 custom: row.try_get("custom")?
./from_row.rs:195:                Ok(($(row.try_get($idx as usize)?,)+))
./any/row.rs:52:    fn try_get_raw<I>(
./any/row.rs:63:            AnyRowKind::Postgres(row) => row.try_get_raw(index).map(Into::into),
./any/row.rs:66:            AnyRowKind::MySql(row) => row.try_get_raw(index).map(Into::into),
./any/row.rs:69:            AnyRowKind::Sqlite(row) => row.try_get_raw(index).map(Into::into),
./any/row.rs:72:            AnyRowKind::Mssql(row) => row.try_get_raw(index).map(Into::into),
./any/row.rs:76:    fn try_get<'r, T, I>(&'r self, index: I) -> Result<T, Error>
./any/row.rs:81:        let value = self.try_get_raw(&index)?;
./postgres/row.rs:26:    fn try_get_raw<I>(&self, index: I) -> Result<PgValueRef<'_>, Error>
./column.rs:31:/// The [`get`] and [`try_get`] methods of [`Row`] accept any type that implements `ColumnIndex`.
./column.rs:40:/// [`try_get`]: crate::row::Row::try_get
./row.rs:65:    /// See [`try_get`](Self::try_get) for a non-panicking version.
./row.rs:73:        self.try_get::<T, I>(index).unwrap()
./row.rs:85:    /// See [`try_get_unchecked`](Self::try_get_unchecked) for a non-panicking version.
./row.rs:93:        self.try_get_unchecked::<T, I>(index).unwrap()
./row.rs:111:    fn try_get<'r, T, I>(&'r self, index: I) -> Result<T, Error>
./row.rs:116:        let value = self.try_get_raw(&index)?;
./row.rs:137:    /// Unlike [`try_get`](Self::try_get), this method does not check that the type
./row.rs:152:    fn try_get_unchecked<'r, T, I>(&'r self, index: I) -> Result<T, Error>
./row.rs:157:        let value = self.try_get_raw(&index)?;
./row.rs:175:    fn try_get_raw<I>(
```

今までのソースで明確に使ってそうとわかるのは `sqlx-core/src/from_row.rs` あたりなので、ここを漁ってみる。
このソースは `FromRow` トレイトを実装している

https://docs.rs/sqlx/latest/sqlx/trait.FromRow.html

より、 `try_get` に関連する記述を拾ってみる

> This trait can be derived by SQLx for any struct. The generated implementation will consist of a sequence of calls to [`Row::try_get`](https://docs.rs/sqlx/latest/sqlx/trait.Row.html#method.try_get "Row::try_get") using the name from each struct field.

FromRow は DB -> 言語の対応を取るためのデコーダと言える。今あるソースを見てみる。 `label_id` 使ってるのはここ

```rust
// repositories/todo.rs
#[derive(Debug, Clone, PartialEq, Eq, FromRow)]
pub struct TodoWithLabelFromRow {
    id: i32,
    text: String,
    completed: bool,
    label_id: Option<i32>,
    label_name: Option<String>,
}
```

DB の型から `TodoWithLabelFromRow` に変換しようとしている場所でおかしいことになってる、ということのように見える。

```rust
// impl TodoRepository for TodoRepositoryForDb {
//   async fn update(&self, id: i32, payload: UpdateTodo) -> anyhow::Result<TodoEntity> {
		let tx = self.pool.begin().await?;
        let old_todo = self.find(id).await?;
        sqlx::query_as::<_, TodoWithLabelFromRow>(  // ← ここの型変数が間違っている
            r#"
            UPDATE todos SET text=$1, completed=$2
            WHERE id=$3
            RETURNING *
            "#
        )
        .bind(payload.text.unwrap_or(old_todo.text))
        .bind(payload.completed.unwrap_or(old_todo.completed))
        .bind(id)
        .fetch_one(&self.pool)
        .await?;
```

Todo テーブルから引いてくるデータなので、渡す型は `TodoFromRow` である必要があった。

これを解消して、改めてテストを流すと以下のエラー。

```
running 1 test
test repositories::todo::test::crud_scenario ... FAILED

failures:

---- repositories::todo::test::crud_scenario stdout ----
thread 'repositories::todo::test::crud_scenario' panicked at '[update] returned Err: error returned from database: column "id" does not exist

Caused by:
    column "id" does not exist', src/repositories/todo.rs:381:14
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace

```
たぶん似たようなことだと思うので、型変数をチェック。それっぽい箇所が一見見つからないので、切り分けのために最後の `find` を削除し、代わりに `TodoEntity` のダミー値を返してみると、アサーションで失敗するようになった。つまり、 `find` の実装がなにかおかしいということになる。

```
failures:

---- repositories::todo::test::crud_scenario stdout ----
thread 'repositories::todo::test::crud_scenario' panicked at 'assertion failed: `(left == right)`
  left: `"foo"`,
 right: `"[crud_scenario] text"`', src/repositories/todo.rs:363:9
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

さらなる切り分けで、 `find` の中で見ている `fold_entities` を削除してダミー値に変更してみる。
すると、こちらも panic ではなくアサーションでの失敗になった。ここで `fold_entities` の実装に問題がある可能性が高いと推測できた

```
failures:

---- repositories::todo::test::crud_scenario stdout ----
thread 'repositories::todo::test::crud_scenario' panicked at 'assertion failed: `(left == right)`
  left: `"test"`,
 right: `"[crud_scenario] text"`', src/repositories/todo.rs:369:9
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

`fold_entities` のシグネチャは想定している通りだし、`update` から渡している入力値の型もただしい。

> fn fold_entities(rows: Vec\<TodoWithLabelFromRow\>) -> Vec\<TodoEntity\> {  }

エラー内容に立ち返ると、 `id` カラムを見ている場所が怪しい。

> error returned from database: column "id" does not exist

DB がエラーを返している、という内容なのでクエリが変、ということになる。

`column "id" does not exist` の部分で sqlx のソースを検索すると、さっきと同じような場所に当たった。

https://docs.rs/sqlx/latest/sqlx/trait.Row.html#method.get

> Panics if the column does not exist or its value cannot be decoded into the requested type. See [`try_get`](https://docs.rs/sqlx/latest/sqlx/trait.Row.html#method.try_get) for a non-panicking version.

たぶん型が違う。ソース色々見てもわからんかったので DB コンテナのログを見てみた。こっちにはログが出ていた。
DB レイヤーのログと推測できたので、早くこっちを見ておけばよかった。

```plain
rust-web-database-1  | 2022-12-14 04:21:11.310 JST [6351] ERROR:  column "id" does not exist at character 89
rust-web-database-1  | 2022-12-14 04:21:11.310 JST [6351] HINT:  There is a column named "id" in table "todo_labels", but it cannot be referenced from this part of the query.
rust-web-database-1  | 2022-12-14 04:21:11.310 JST [6351] STATEMENT:  
rust-web-database-1  | 	                INSERT INTO todo_labels (todo_id, label_id)
rust-web-database-1  | 	                SELECT $1, id
rust-web-database-1  | 	                FROM unnest($2);
```

他の同様のクエリと比べると `unnest` の部分が異なる。

`create()` の中でではこう書いている。 `FROM unnest(..) as t(id)`としていて、`FROM` のもととなる一時テーブルの列が足りてないと言われている。

```rust
INSERT INTO todo_labels (todo_id, label_id)
SELECT $1, id
FROM unnest($2) as t(id);
```

最後の `as t(id)` を付けたら、ようやく todo repository 以下のテストが通った。

```
$ make test-todo                                                                                                                                                                                                                                2 ↵
cargo test -- repositories::todo::test::crud_scenario
warning: associated function is never used: `new`
   --> src/repositories/label.rs:193:16
    |
193 |         pub fn new(name: String) -> Self {
    |                ^^^
    |
    = note: `#[warn(dead_code)]` on by default

warning: `rust_web` (bin "rust_web" test) generated 1 warning
    Finished test [unoptimized + debuginfo] target(s) in 0.16s
     Running unittests src/main.rs (target/debug/deps/rust_web-375c8819c70e86e0)

running 1 test
test repositories::todo::test::crud_scenario ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 10 filtered out; finished in 0.11s
```

ここまででトラブルシューティングは一段落。

ただし、DB レイヤ含めた全テストの実行ではまだ落ちるので、次はそちらを解消する。
次は外部キー制約。 `create` で失敗している。

```
$ make test
cargo test
   Compiling rust_web v0.1.0 (/Users/hassaku/personal-work/rust-web)
warning: associated function is never used: `new`
   --> src/repositories/label.rs:193:16
    |
193 |         pub fn new(name: String) -> Self {
    |                ^^^
    |
    = note: `#[warn(dead_code)]` on by default

warning: `rust_web` (bin "rust_web" test) generated 1 warning
    Finished test [unoptimized + debuginfo] target(s) in 3.86s
     Running unittests src/main.rs (target/debug/deps/rust_web-375c8819c70e86e0)

running 11 tests
test repositories::todo::test_utils::test::fold_entities_test ... ok
test repositories::label::test_utils::test::label_crud_scenario ... ok
test repositories::todo::test_utils::test::todo_crud_scenario ... ok
test test::should_get_all_todos ... ok
test test::should_delete_todo ... ok
test test::should_return_hello_world ... ok
test test::should_find_todo ... ok
test test::should_update_todo ... ok
test test::should_created_todo ... ok
test repositories::todo::test::crud_scenario ... FAILED
test repositories::label::test::crud_scenario ... ok

failures:

---- repositories::todo::test::crud_scenario stdout ----
thread 'repositories::todo::test::crud_scenario' panicked at '[create] returned Err: error returned from database: insert or update on table "todo_labels" violates foreign key constraint "todo_labels_label_id_fkey"

Caused by:
    insert or update on table "todo_labels" violates foreign key constraint "todo_labels_label_id_fkey"', src/repositories/todo.rs:346:14
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace


failures:
    repositories::todo::test::crud_scenario

test result: FAILED. 10 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.15s

error: test failed, to rerun pass '--bin rust_web'
make: *** [test] Error 101
```

外部キー制約違反とのこと。何回か回しても同じ結果になるので、事後の DB 状態を見て考察する。

```
todos=# select * from todos;
 id |             text             | completed 
----+------------------------------+-----------
 36 | [crud_scenario] text         | f
 38 | [crud_scenario] text         | f
 25 | [crud_scenario] text         | f
 26 | [crud_scenario] text         | f
 27 | [crud_scenario] updated text | t
 28 | [crud_scenario] text         | f
 29 | [crud_scenario] updated text | t
 30 | [crud_scenario] updated text | t
 31 | [crud_scenario] updated text | t
 32 | [crud_scenario] updated text | t
 33 | [crud_scenario] updated text | t
 34 | [crud_scenario] updated text | t
(12 rows)

todos=# select * from labels;
 id | name 
----+------
(0 rows)

todos=# select * from todo_labels;
 id | todo_id | label_id 
----+---------+----------
(0 rows)
```

`todo_labels` にかけた外部キー制約は遅延制約なので、おそらくは「外部キー制約が適用された状態」のデータで悪さをしていると予想される。

エラーの箇所を抜き出すとこちら
> thread 'repositories::todo::test::crud_scenario' panicked at '[create] returned Err: **error returned from database: insert or update on table "todo_labels" violates foreign key constraint "todo_labels_label_id_fkey"**

そして、何回か実行すると再現性がない結果が返ってくる。以下は異なるパターン。こちらは `label` の方が失敗する。マルチスレッドで実行しておかしなことになっている様子が見える

```
running 11 tests
test repositories::todo::test_utils::test::fold_entities_test ... ok
test repositories::todo::test_utils::test::todo_crud_scenario ... ok
test repositories::label::test_utils::test::label_crud_scenario ... ok
test test::should_delete_todo ... ok
test test::should_return_hello_world ... ok
test test::should_find_todo ... ok
test test::should_get_all_todos ... ok
test test::should_created_todo ... ok
test test::should_update_todo ... ok
test repositories::label::test::crud_scenario ... FAILED
test repositories::todo::test::crud_scenario ... ok

failures:

---- repositories::label::test::crud_scenario stdout ----
thread 'repositories::label::test::crud_scenario' panicked at 'assertion failed: `(left == right)`
  left: `1`,
 right: `0`', src/repositories/label.rs:167:9
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

そして、外部キー制約で失敗するパターンでラベル作成 or フェッチの処理を print してみると「ラベルがすでにある」状態と出る。テストする前の DB はラベルがないので、テストの実行順序に依存して結果が変わっているとわかる

```
---- repositories::todo::test::crud_scenario stdout ----
label exists
thread 'repositories::todo::test::crud_scenario' panicked at '[create] returned Err: error returned from database: insert or update on table "todo_labels" violates foreign key constraint "todo_labels_label_id_fkey"

Caused by:
    insert or update on table "todo_labels" violates foreign key constraint "todo_labels_label_id_fkey"', src/repositories/todo.rs:348:14
```

Label repo の方に仕込んでいたクリンナップコードを消した。これで順序の問題は今後 `Duplicated Err` として報告されるようになった。
そして、全データを削除してもう一度テストを実行する。

```
todos=# delete from todos;
DELETE 13
todos=# delete from labels;
DELETE 1
todos=# delete from todo_labels ;
DELETE 0
```

今度は2箇所で失敗する。

```
make test                                                                                                                                                                                                                                     2 ↵
cargo test
warning: associated function is never used: `new`
   --> src/repositories/label.rs:172:16
    |
172 |         pub fn new(name: String) -> Self {
    |                ^^^
    |
    = note: `#[warn(dead_code)]` on by default

warning: `rust_web` (bin "rust_web" test) generated 1 warning
    Finished test [unoptimized + debuginfo] target(s) in 0.32s
     Running unittests src/main.rs (target/debug/deps/rust_web-375c8819c70e86e0)

running 11 tests
test repositories::todo::test_utils::test::fold_entities_test ... ok
test repositories::todo::test_utils::test::todo_crud_scenario ... ok
test repositories::label::test_utils::test::label_crud_scenario ... ok
test test::should_delete_todo ... ok
test test::should_return_hello_world ... ok
test test::should_find_todo ... ok
test test::should_get_all_todos ... ok
test test::should_created_todo ... ok
test test::should_update_todo ... ok
test repositories::label::test::crud_scenario ... FAILED
test repositories::todo::test::crud_scenario ... FAILED

failures:

---- repositories::label::test::crud_scenario stdout ----
thread 'repositories::label::test::crud_scenario' panicked at 'assertion failed: `(left == right)`
  left: `1`,
 right: `0`', src/repositories/label.rs:146:9
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace

---- repositories::todo::test::crud_scenario stdout ----
label not exists
thread 'repositories::todo::test::crud_scenario' panicked at '[create] returned Err: error returned from database: insert or update on table "todo_labels" violates foreign key constraint "todo_labels_label_id_fkey"

Caused by:
    insert or update on table "todo_labels" violates foreign key constraint "todo_labels_label_id_fkey"', src/repositories/todo.rs:348:14


failures:
    repositories::label::test::crud_scenario
    repositories::todo::test::crud_scenario

test result: FAILED. 9 passed; 2 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.09s

```