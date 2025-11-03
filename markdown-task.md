Welcome to **TreeLife**, your guide to learning about the beauty diversity and importance of trees around the world.

---
### About Us
At TreeLife, we're passionate about forests and green living.

Our mission is to:
- Educate people about the different types of trees.
- Promote sustainable forestry.
- Encourage reforestation projects.
 
> "The best time to plant a tree was 20 years ago. The second best time is now." — Chinese Proverb

---
### Featured Trees 
**Oak Tree**

**Scientific Name**: Quercus robur

Known for its strength and longetivity, the oak is a symbol of endurance.
![Oak Tree](https://images.unsplash.com/photo-1611859328053-3cbc9f9399f4?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&q=80&w=726)

---
**Pine Tree**

**Scientific Name**: *Pinus*

![Pine Tree](https://images.unsplash.com/photo-1551120738-c3fcea8d0cf8?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8N3x8cGluZSUyMHRyZWV8ZW58MHx8MHx8fDA%3D&auto=format&fit=crop&q=60&w=400)

---
### Tree Identification Tool
You can use this simple **Javascript** function to identify a tree by its characteristics:

```
function identify_tree(leaf_shape, region){
  if (leaf_shape == "needle" && region == "cold"){
        return "Pine Tree"
     } else if (leaf_shape == "broad" && region == "temperate"){
        return "Oak Tree"
     } else {
        return "Unknown Tree"
     }

}
console.log(identify_tree("needle", "cold"))
```
