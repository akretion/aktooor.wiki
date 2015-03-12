Aktooor supports editing Odoo records along with their nested associations in a transactional way in a single form. For instance, you can edit a sale order along with its lines much like in the official Odoo web client.

You need to have [cocoon](https://github.com/nathanvda/cocoon) Javascript loaded in your Rails application.js with:
```
//= require cocoon
```

Then an ooor_form_for you can included o2m nested associations with simple_fields_for such as:

```html
<%= ooor_form_for(@product) do |f| %>
  <%= f.simple_fields_for :image_ids do |e| %>
    <%= render 'image', :f => e %>
  <% end %>
<% end %>
```

You can specify the view template for the display of the existing o2m records and for the edition of the new ones created inline inside the simple_fields_for block.
In this example, 'image' is a partial suh as _image.html.erb:

```html
<div class='nested-fields col-sm-6 center-block'>

 <fieldset class='inputs'>
    <%= f.ooor_input :url, label: 'Imagem', widget: 'image' %>
    <%= f.ooor_input :name, label: 'Descrição', placeholder: 'legenda da foto', label_html: { class: 'col-sm-12' } %>
    <i class="fa fa-times-circle-o"></i> <%= link_to_remove_association "Remover Imagem", f %>
 </fieldset>

</div>
```

Note: the nested-fields class, the fieldset and partial structure is essential for cocoon to work properly.