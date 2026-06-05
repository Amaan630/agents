The primary key of all tables should be named `id`.

For all tables that you add, you should make the `id` field a ULID. Attached are Laravel's docs on ULID:

```
If you wish, you may choose to utilize "ULIDs" instead of UUIDs. ULIDs are similar to UUIDs; however, they are only 26 characters in length. Like ordered UUIDs, ULIDs are lexicographically sortable for efficient database indexing. To utilize ULIDs, you should use the Illuminate\Database\Eloquent\Concerns\HasUlids trait on your model. You should also ensure that the model has a ULID equivalent primary key column:

use Illuminate\Database\Eloquent\Concerns\HasUlids;
use Illuminate\Database\Eloquent\Model;

class Article extends Model
{
    use HasUlids;

    // ...
}

$article = Article::create(['title' => 'Traveling to Asia']);

$article->id; // "01gd4d3tgrrfqeda94gdbtdk5c"
```

Don't edit an existing migration.

You shoudl always aim to add indexes that will make the performance of the app unbelievably fast, like under 100ms for each page. Name each index yourself to avoid going over the MySQL limit.
