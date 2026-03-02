# CS360
Briefly summarize the requirements and goals of the app you developed. What user needs was this app designed to address?
  The goal of this project was to create an inventory management system that allows users to maintain real-time tracking of item quantities. The requirements of this project included using SQLite database shell to support CRUD operations. This was app was designed to address user needs for small-medium businesses to receive notificaitons when quanitites of items become zero, ensure data is secured, and stock levels are tracked in real time.
  
What screens and features were necessary to support user needs and produce a user-centered UI for the app? How did your UI designs keep users in mind? Why were your designs successful?
  Necessary screens included LoginActivity, which was a secure login screen where users can login or create and account. Also DataActivity was a grid view to display inventory items clearly and concisely. I input a FAB to add items fast and easily, as well as a delete button next to each inventory item. 
  
How did you approach the process of coding your app? What techniques or strategies did you use? How could those techniques or strategies be applied in the future?
  I used a modular approach, seperating database logic(DatabaseHelper) from UI logic(DataActivity), as well as a data-user bridge(ItemAdapter).
  
How did you test to ensure your code was functional? Why is this process important, and what did it reveal?
  I tested to ensure the code was functional by using the android emulator. I added items, deeleted them, etc. Upon testing, I found there was an ID mess up between my java and XML  files. once corrected, the Recycler view, or grid, appeared as intended.
  
Consider the full app design and development process from initial planning to finalization. Where did you have to innovate to overcome a challenge?
  The main challenge I faced was implementing a SMS user permission. I had to innovate by creating a permission check box that triggered a dialog when the user either elected to or did not elect to subscribe to SMS notificaitons.
  
In what specific component of your mobile app were you particularly successful in demonstrating your knowledge, skills, and experience?
  I was successfull in implementing the ItemAdapter and RecyclerCiew integration. This showed by ability to manage complex data structures and hande real-time UI updates.
