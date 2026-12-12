# Plugin.Uno.MVVMExpress.Pagination

Paging and search debounce for **MVVMExpress** lists.

[![NuGet](https://img.shields.io/nuget/v/Plugin.Uno.MVVMExpress.Pagination.svg?label=NuGet)](https://www.nuget.org/packages/Plugin.Uno.MVVMExpress.Pagination)

```csharp
var page = new DelegatePagedCollection<Product>(
  (skip, take, ct) => catalog.ListAsync(skip, take, ct),
  pageSize: 20);

await page.RefreshAsync();
await page.LoadMoreAsync();
```

`PagedCollection<T>` uses `ObservableRangeCollection<T>` so each page is one collection reset. For a live inbox use `SnapshotCollection<T>` (load once, no threshold). `SearchQuery.Text` binds to an `Entry`; filter from `CommittedText`. Do not two-way bind Android `SearchBar`.

## Install

```bash
dotnet add package Plugin.Uno.MVVMExpress.Pagination
```

Target framework: `net10.0, net11.0`. Depends on [Core](https://www.nuget.org/packages/Plugin.Uno.MVVMExpress.Core). Version `1.0.2`.

## Related

Product docs: [repository README](https://github.com/nuvyntralabs/Plugin.Uno.MVVMExpress). License: MIT. Niladri Padhy / MauiEssentials.
