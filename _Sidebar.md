<script>
function show_block(){
   if(document.getElementById("hoge").style.display == ""){
      document.getElementById("hoge").style.display = "none";
   }else{
      document.getElementById("hoge").style.display = "";
   }
}
</script>
1. [RPA_課題管理表](https://github.com/kztma/sample/wiki/RPA%E8%AA%B2%E9%A1%8C%E7%AE%A1%E7%90%86%E8%A1%A8)  

<a href="javascript:void(0)" onclick="show_block();">表示切替</a>
<div id="hoge" style="display:none;">
  No1  
  No2  
  No3  

</div>