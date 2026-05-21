## Update: Response From Kyle Mathews

Kyle Mathews wrote a detailed response to this feedback here:

https://gist.github.com/KyleAMathews/932948d2052ef2113adae60c749e994b

First of all, thanks a lot to Kyle for such a detailed response and for clarifying the intended TanStack DB mental model. It helped me understand several parts of the API better.

# tanstack-db-feedback

I keep trying to deep dive into TanStack DB, but my DX from the very start has been awful.

It looks great on paper, but every time I try to actually use it, I feel boxed in by the API. And every time, I start thinking I should continue working on my own thing for easy optimistic updates, where I glue MobX and TanStack Query together.

## Multiple Queries for a Single Collection

The first thing I really dislike is that I can’t define multiple queries for a single collection.

I want one store for a specific entity type, but that entity can come from different API endpoints.

For example, an app may display documents, but the API has different endpoints for them:

```txt
/api/documents/preview
/api/documents?search=1234&param=my%20param
/api/documents/deleted
```

As far as I can tell, this is not possible without weird hacks.

In my `mobx-query` library, I can define multiple different queries, and they can all store and dedupe data into a single collection. Example:

```ts
export class DocumentsStore {
  readonly documentsPreviewQuery = new QueryMany({
    entity: Document,
    queryKey: () => ['preview'],
    queryFn: (_, { db }) => {
      return db
        .select()
        .from(document)
        .where(isNull(document.folderId))
        .orderBy(nullsLast(desc(document.isPinned)), desc(document.updatedAt))
        .limit(5)
    },
  })

  readonly documentByIdQuery = new QueryOne({
    entity: Document,
    queryKey: () => ['byId'],
    queryFn: async (documentId: string, ctx) => {
      return ctx.db.query.document.findFirst({
        where: {
          id: documentId,
        },
        with: {
          labels: true,
        },
      })
    },
  })
}
```

## Custom Computed Select Fields

I also can’t figure out how to create custom computed select fields, assuming it’s even possible.

I want to do something like this:

```ts
export const documentSelector = (document: Ref<SelectDocumentSchema>) => ({
  ...document,
  displayTitle: document.title || 'Untitled document',
})
```

But because `document.title` is not actually a value here, this does not work.

In my library, I just use MobX computeds for this.

## Local-Only Updates Before Triggering a Server Call

The next case may be possible, but I can’t find a good example in the docs.

Imagine we have an input. While the user types, I want to update a record in the collection without triggering an actual server call. The server call should only happen when the input loses focus.

When I try to combine `collection.update` with `collection.utils.writeUpdate` for a direct write, things just break.

In my thing, you can optimistically mutate a record, then manually call the mutation wherever you need it. If the mutation fails, it rolls back to the initial server state. Example:

```ts
const DocumentEditorView = ({ document }: { document: Document }) => {
  const saveTitle = document.updateMutation.useMutation()
  const saveContent = document.updateContentMutation.useMutation()

  // Update title on input change only in collection
  const handleSetTitle = (title: string) => {
    document.title = title
  }

  // Send request to server with updated title
  // Will auto invalidate queries and rollback to original state on request error
  const handleSaveTitle = () => saveTitle()
  
  const throttledSave = useThrottledCallback(() => saveContent(), {
    leading: false,
    wait: 1000,
  })

  const handleOnValueChange = (value: DocumentType) => {
    document.content = value
    throttledSave()
  }

  return (
    <div className="flex flex-1 flex-col overflow-hidden">
      <Editor
        title={document.title}
        onTitleChange={handleSetTitle}
        value={document.content}
        onValueChange={handleOnValueChange}
        onTitleBlur={handleSaveTitle}
      />
    </div>
  )
}
```

Minimal entity api representation:

```ts
export class Document extends Entity<
  SelectDocumentSchema | CreateDocumentSchema
> {
  id: string = crypto.randomUUID()

  createdAt: Date = new Date()
  @observable accessor updatedAt: Date = new Date()
  @observable accessor movedToTrashAt: Date | null = null
  @observable accessor archivedAt: Date | null = null

  @observable accessor title: string = ''
  @observable accessor isPinned: boolean = false
  @observable accessor content: unknown = null
  @observable accessor sortOrder: number | null = null

  @observable accessor folderId: string | null = null

  @computed get displayTitle() {
    return this.title || 'Untitled document'
  }

  readonly updateContentMutation = new UpdateMutation({
    entity: Document,
    instance: this,
    mutationFn: async (_, { db }) => {
      await db
        .update(document)
        .set({
          content: this.content,
        })
        .where(eq(document.id, this.id))
    },
    invalidationStrategy: OptimisticMutationInvalidationStrategy.NONE,
  })

  readonly updateMutation = new UpdateMutation({
    entity: Document,
    instance: this,
    mutationFn: async (_, { db }) => {
      await db
        .update(document)
        .set({
          title: this.title || null,
          content: this.content,
          folderId: this.folderId,
          isPinned: this.isPinned,
          sortOrder: this.sortOrder,
        })
        .where(eq(document.id, this.id))
    },
  })

  readonly deleteMutation = new DeleteMutation({
    entity: Document,
    instance: this,
    mutationFn: async (_, { db }) => {
      await db.delete(document).where(eq(document.id, this.id))
    },
  })
}
```

## Final Thoughts

Maybe I’m just trying to make TanStack DB work in a way it is not designed for. Maybe my mental model is wrong, and I’m approaching it from the perspective of how I personally want entity stores, queries, mutations, and optimistic updates to work.

The frustrating part is that I actually really want to use TanStack DB. I like the idea behind it, and on paper it solves a lot of problems I care about. But in practice, every time I try to use it for my actual app patterns, I keep running into limitations or API decisions that do not fit how I want to structure my data layer.

So it’s not that I think TanStack DB is bad. It just does not work for me right now. I can’t shift my thinking enough to make it feel natural, and every attempt pushes me back toward building my own MobX + TanStack Query based solution.
