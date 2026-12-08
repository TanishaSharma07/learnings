in react, data is either transferred in the form of props from parent to child or child needs to transfer something to parent
EXAMPLE-- Weather widget
a main weatherApp component (recieves City from search comp , fetch that city data, transfer data to displayInfo comp)
## city of search is needed by info_Comp but siblings can't share directly
# How City is passed from child to parent
parent need city to fetch data,
so the fxn of parent needs city is passed as a prop in Search_component with city as parameter
as the Search gets city from form it calls that prop fxn with city parameter
# how parent send data to child
parent fetch data of that city.
pass it as prop to the display component
