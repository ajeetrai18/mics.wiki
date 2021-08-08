key: 
1) immutable objects like strings, integers, and tuples as keys, but lists and dictionaries are not allowed as they are mutable
2) Key must be Unique
value:
1) primitive types like strings and floats, objects,dictionaries

Creation and Deletion
empty1 = {}
empty2 = dict()

data = {
    "beer_data": "beers",
    "brewery_data": "breweries"
}

# Using keyword arguments
data2 = dict(beer_data="beers", brewery_data="breweries")

# Using a list of tuples
t_list = [("beer_data", "beers"), ("brewery_data", "breweries")]
data3 = dict(t_list)

if data == data2 and data2 == data3:
    print(True)

#Delete a dictonary
del data2

#Accessing Items
x=data['beer_data']
#Get Keys
data.keys()
#Get Values
data.values()