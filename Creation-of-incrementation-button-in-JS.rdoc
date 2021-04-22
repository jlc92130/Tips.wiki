## HTML

<td >
<div class="input-group">
 <span class="input-group-btn mt-1">
   <button type="button" id="minus-${idx}" class="btn quantity-btn-minus btn-sm btn-danger btn-number"  data-type="minus" data-id="`+sd.id+`">
     <i class="far fa-sm fa-minus-square"></i>
   </button>
 </span>
 <input style="width: 40px" type="text" id="qty" name="quantity" class="form-control input-number" data-id="`+sd.id+`" value="`+sd.quantity+`" min="1" max="10">
 <span class="input-group-btn mt-1">
   <button type="button" id="plus-${idx}" class="btn btn-sm quantity-btn-plus btn-success btn-number" data-type="plus" data-id="`+sd.id+`">
     <i class="far fa-sm fa-plus-square"></i>
   </button>
 </span
</div>
</td>
