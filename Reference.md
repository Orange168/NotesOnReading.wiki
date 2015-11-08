- ListView
```java
public boolean onQueryTextChange(String newText) {
    if (TextUtils.isEmpty(newText)) {
        mListView.clearTextFilter();
    } else {//can auto show Big "newText" on the display
        mListView.setFilterText(newText.toString());
    }
    return true;
}
```