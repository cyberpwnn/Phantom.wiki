# Making Books are Simple
``` java
//Create a book instance to fill with "pages"
GBook book = new GBook(C.AQUA + "Book Title", C.LIGHT_PURPLE + "cyberpwn");

//Add GPages
GPage page = new GPage().put("Title", "Text, Text Text").put("Title", "Text");
book.addPage(page);
		
//You can just add them quicker like so
book.addPage(new GPage().put("Title", "Text").put("Title 2", "Text 2"));

//Now we need to make the book
ItemStack itemBook = book.toBook();
```