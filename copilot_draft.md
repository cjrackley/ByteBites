classDiagram
    class food_item {
        +String name
        +float price
        +String category
        +float popularity_rating
    }

    class customer {
        +String name
        +List~cart~ purchase_history
        +bool verified_identity
    }

    class menu {
        +Set~food_item~ food_items
        +add_item(item: food_item) void
        +filter_by_category(category: String) Set~food_item~
    }

    class cart {
        +Set~food_item~ food_items
        +add_item(item: food_item) void
        +calculate_total() float
    }

    menu "1" o-- "*" food_item : contains
    cart "1" o-- "*" food_item : contains
    customer "1" *-- "*" cart : purchase_history