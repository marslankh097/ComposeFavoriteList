![Preview](1.PNG) 
![Preview](2.PNG) 

![Preview](boundaries.PNG) 

logic kaise kaam karega, uske liye yeh steps hain:

Static Data Insert Karna (Table 1):

Pehle SharedViewModel mein ek function insertStaticData() bana hai, jo Table 1 (static data) mein initial data dalta hai agar woh pehle se maujood nahi hai.

Fragment 1 mein jab aap screen pe data dekh rahe ho, to SharedViewModel ka staticItems LiveData observe karte hain aur Table 1 ka data dikhaate hain.

Table 1 ka Data Display Karna:

Fragment 1 mein RecyclerView ya ListView use karke Table 1 (static items) ka data display karna hoga.

Jab aap kisi item par click karenge, to us item ko SharedViewModel mein pass kiya jayega aur usse Table 2 mein daal diya jayega.

Data Add Karna Table 2 mein (on Button Click):

Jab aap Fragment 1 mein kisi item ko select karenge aur button press karenge, to SharedViewModel ka addFavoriteItem() function call hoga.

Is function ke andar, ItemEntity ka isFavorite flag true ho jayega, jo us item ko Table 2 mein mark karega.

SharedViewModel ka Use:

SharedViewModel dono fragments ko data share karne ke liye use hota hai. Aap staticItems aur favoriteItems ko observe kar sakte ho aur dono fragments mein ek hi view model use karte hain.

Isse aap Fragment 1 se Fragment 2 tak data ko transfer kar sakte hain aur Table 2 mein items ko add kar sakte hain.

TabLayout aur Fragments ka Use:

TabLayout ko use karke aapko do tabs chahiye, ek Fragment 1 (Table 1) ke liye aur doosra Fragment 2 (Table 2) ke liye.

Jab aap Fragment 1 se Fragment 2 pe switch karenge, to Table 2 ka data, jo ki SharedViewModel se populate hoga, dikhai dega.

TabLayout ke andar ViewPager ka use karke aapko fragments ko swipeable banana hoga.

Fragment 2 mein Data Display Karna:

Fragment 2 mein, aapko Table 2 ka data display karna hoga, jo SharedViewModel ke favoriteItems LiveData se aaye ga.

Jaise hi Table 1 mein koi item add hoga (via button click), Table 2 (Fragment 2) mein us item ka data instantly update ho jayega, kyunki LiveData observe ho raha hai.

Steps summary:

Fragment 1:

RecyclerView mein staticItems display.

Button click par, SharedViewModel mein addFavoriteItem call karo.

Fragment 2:

RecyclerView mein favoriteItems display ho.

TabLayout aur ViewPager ke through fragment switching karein.

SharedViewModel:

LiveData ko observe karte hue data ko update karo.

addFavoriteItem() function ko button click par call karo.