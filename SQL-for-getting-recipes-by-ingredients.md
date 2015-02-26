This is the SQL for finding recipes based on ingredients. The list of ingredients should be possible to change ( i can show you how to do this). It will
return the results in order of exact matches, followed by exact subsets, followed by matches where there are other ingredients. 

This one will show the results without the actual ingredients
```
select  s.recipe_id, s.recipe_name, s.description, count(s.ingredient_name) as matching, ni.number_ingredients, count(s.ingredient_name) / ni.number_ingredients as match_rate
from
(
	select DISTINCT r.recipe_id, r.recipe_name, r.description, i.ingredient_name
	from recipes r, ingredients i, recipes_ingredients ri
	where
	ri.recipe_id = r.recipe_id and
	ri.ingredient_id = i.ingredient_id and
	(
		i.ingredient_name = "red onion" OR
		i.ingredient_name = "vegetable oil" or
        i.ingredient_name = "thai green curry paste" or
        i.ingredient_name = "light coconut milk" or
        i.ingredient_name = "fish sauce" or
        i.ingredient_name = "limes" or
        i.ingredient_name = "brined green peppercorn" or
        i.ingredient_name = "green beans" or
        i.ingredient_name = "skinless chicken breasts" or
        i.ingredient_name = "basil leaves" or
        i.ingredient_name = "basmati rice" 
	)
	order by recipe_name
	) s


inner join (
    select ri.recipe_id, count(ri.ingredient_id) as number_ingredients
	from recipes_ingredients ri
	group by recipe_id
) ni
on s.recipe_id = ni.recipe_id
group by recipe_name
order by match_rate desc, matching, recipe_name
```

This one will show it with duplicate rows to show each ingredient
```
select * from
(
	select  s.recipe_id, s.recipe_name, s.description, count(s.ingredient_name) as matching, ni.number_ingredients, count(s.ingredient_name) / ni.number_ingredients as match_rate
	from
	(
		select DISTINCT r.recipe_id, r.recipe_name, r.description, i.ingredient_name
		from recipes r, ingredients i, recipes_ingredients ri
		where
		ri.recipe_id = r.recipe_id and
		ri.ingredient_id = i.ingredient_id and
		(
			i.ingredient_name = "red onion" OR
			i.ingredient_name = "vegetable oil" or
	        i.ingredient_name = "thai green curry paste" or
	        i.ingredient_name = "light coconut milk" or
	        i.ingredient_name = "fish sauce" or
	        i.ingredient_name = "limes" or
	        i.ingredient_name = "brined green peppercorn" or
	        i.ingredient_name = "green beans" or
	        i.ingredient_name = "skinless chicken breasts" or
	        i.ingredient_name = "basil leaves" or
	        i.ingredient_name = "basmati rice" 
		)
		order by recipe_name
		) s


	inner join (
	    select ri.recipe_id, count(ri.ingredient_id) as number_ingredients
		from recipes_ingredients ri
		group by recipe_id
	) ni
	on s.recipe_id = ni.recipe_id
	group by recipe_name
	order by match_rate desc, matching, recipe_name
) m

inner join recipe_with_ingredients rwi on m.recipe_id = rwi.recipe_id
```

