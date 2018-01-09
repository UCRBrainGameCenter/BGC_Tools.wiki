# Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public function `[`toggleVisibility`](#dynsections_8js_1a1922c462474df7dfd18741c961d59a25)`(linkObj)`            | 
`public function `[`updateStripes`](#dynsections_8js_1a8f7493ad859d4fbf2523917511ee7177)`()`            | 
`public function `[`toggleLevel`](#dynsections_8js_1a19f577cc1ba571396a85bb1f48bf4df2)`(level)`            | 
`public function `[`toggleFolder`](#dynsections_8js_1af244da4527af2d845dca04f5656376cd)`(id)`            | 
`public function `[`toggleInherit`](#dynsections_8js_1ac057b640b17ff32af11ced151c9305b4)`(id)`            | 
`public `[`b`](#jquery_8js_1a2fa551895933fae935a0a6b87282241d)` `[`extend`](#jquery_8js_1a5fb206c91c64d1be35fde236706eab86)`({cssHooks:{opacity:{get:function(bw, bv){`[`if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bv){var e=[Z](#jquery_8js_1adc18d83abfd9f87d396e8fd6b6ac0fe1)(bw,"opacity","opacity");return e===""?"1":e}else{return bw.style.opacity}}}}, cssNumber:{fillOpacity:true, fontWeight:true, lineHeight:true, opacity:true, orphans:true, widows:true, zIndex:true, zoom:true}, cssProps:{"float":b.support.cssFloat?"cssFloat":"styleFloat"}, style:function(bx, bw, bD, by){[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(!bx\|\|bx.nodeType===3\|\|bx.nodeType===8\|\|!bx.style){return}var bB, bC, bz=b.camelCase(bw), bv=bx.style, bE=b.cssHooks[bz];bw=b.cssProps[bz]\|\|bz;[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bD!==[L](#jquery_8js_1a38ee4c0b5f4fe2a18d0c783af540d253)){bC=typeof bD;[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bC==="string"&&(bB=I.exec(bD))){bD=(+(bB[1]+1)*+bB[2])+parseFloat([b.css](#jquery_8js_1a89ad527fcd82c01ebb587332f5b4fcd4)(bx, bw));bC="number"}if(bD==null\|\|bC==="number"&&isNaN(bD)){return}[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bC==="number"&&!b.cssNumber[bz]){bD+="px"}if(!bE\|\|!("set"in bE)\|\|(bD=bE.set(bx, bD))!==[L](#jquery_8js_1a38ee4c0b5f4fe2a18d0c783af540d253)){try{bv[bw]=bD}catch(bA){}}}else{[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bE &&"get"in bE &&(bB=bE.get(bx, false, by))!==[L](#jquery_8js_1a38ee4c0b5f4fe2a18d0c783af540d253)){return bB}return bv[bw]}}, css:function(by, bx, bv){var bw, e;bx=b.camelCase(bx);e=b.cssHooks[bx];bx=b.cssProps[bx]\|\|bx;[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bx==="cssFloat"){bx="float"}if(e &&"get"in e &&(bw=e.get(by, true, bv))!==[L](#jquery_8js_1a38ee4c0b5f4fe2a18d0c783af540d253)){return bw}else{[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)([Z](#jquery_8js_1adc18d83abfd9f87d396e8fd6b6ac0fe1)){return [Z`](#jquery_8js_1adc18d83abfd9f87d396e8fd6b6ac0fe1)(by, bx)}}}, swap:function(bx, bw, by){var e={};for(var bv in bw){e[bv]=bx.style[bv];bx.style[bv]=bw[bv]}by.call(bx);for(bv in bw)`{bx.style[bv]=e[bv]}}})`            | 
`public `[`b`](#jquery_8js_1a2fa551895933fae935a0a6b87282241d)` `[`each`](#jquery_8js_1a871ff39db627c54c710a3e9909b8234c)`(function(bv, e){b.cssHooks`[`e]={get:function(by, bx, bw){var bz;[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bx){[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(by.offsetWidth!==0){return [p](#jquery_8js_1a2335e57f79b6acfb6de59c235dc8a83e)(by, e, bw)}else{b.swap(by, a7, function(){bz=[p](#jquery_8js_1a2335e57f79b6acfb6de59c235dc8a83e)(by, e, bw)})}return bz}}, set:function(bw, bx){[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bc.test(bx)){bx=parseFloat(bx);[if`](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bx >=0)`{return bx+"px"}}else{return bx}}}})`            | 
`public  `[`if`](#jquery_8js_1a9db6d45a025ad692282fe23e69eeba43)`(!b.support. opacity)`            | 
`public  `[`b`](#jquery_8js_1a2fa551895933fae935a0a6b87282241d)`(function(){`[`if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(!b.support.reliableMarginRight){b.cssHooks.marginRight={get:function(bw, bv){var e;b.swap(bw,{display:"inline-block"}, function(){[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bv){e=[Z`](#jquery_8js_1adc18d83abfd9f87d396e8fd6b6ac0fe1)(bw,"margin-right","marginRight")}else{e=bw.style.marginRight}})`;return e}}}})`            | 
`public  `[`if`](#jquery_8js_1a30d3d2cd5b567c9f31b2aa30b9cb3bb8)`(av.defaultView &&av.defaultView. getComputedStyle)`            | 
`public  `[`if`](#jquery_8js_1a2c54bd8ed7482e89d19331ba61fe221c)`(av.documentElement. currentStyle)`            | 
`public function `[`p`](#jquery_8js_1a2335e57f79b6acfb6de59c235dc8a83e)`(by,bw,bv)`            | 
`public  `[`if`](#jquery_8js_1a42cbfadee2b4749e8f699ea8d745a0e4)`(b.expr &&b.expr. filters)`            | 
`public function `[`convertToId`](#search_8js_1a196a29bd5a5ee7cd5b485e0753a49e57)`(search)`            | 
`public function `[`getXPos`](#search_8js_1a76d24aea0009f892f8ccc31d941c0a2b)`(item)`            | 
`public function `[`getYPos`](#search_8js_1a8d7b405228661d7b6216b6925d2b8a69)`(item)`            | 
`public function `[`SearchBox`](#search_8js_1a52066106482f8136aa9e0ec859e8188f)`(name,resultsPath,inFrame,label)`            | 
`public function `[`SearchResults`](#search_8js_1a9189b9f7a32b6bc78240f40348f7fe03)`(name)`            | 
`public function `[`setKeyActions`](#search_8js_1a98192fa2929bb8e4b0a890a4909ab9b2)`(elem,action)`            | 
`public function `[`setClassAttr`](#search_8js_1a499422fc054a5278ae32801ec0082c56)`(elem,attr)`            | 
`public function `[`createResults`](#search_8js_1a6b2c651120de3ed1dcf0d85341d51895)`()`            | 
`public function `[`init_search`](#search_8js_1ae95ec7d5d450d0a8d6928a594798aaf4)`()`            | 
`public  `[`if`](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)`(! window)`            | 
`public function `[`show`](#svgpan_8js_1aa8d9f2083cafa2af98efafed94901079)`()`            | Show the graph in the middle of the view, scaled to fit
`public function `[`init`](#svgpan_8js_1a898016c74bec720a57cce798a2ed4ee2)`(evt)`            | Register handlers
`namespace `[`BGCTools`](#namespace_b_g_c_tools) | 

## Members

#### `public function `[`toggleVisibility`](#dynsections_8js_1a1922c462474df7dfd18741c961d59a25)`(linkObj)` 

#### `public function `[`updateStripes`](#dynsections_8js_1a8f7493ad859d4fbf2523917511ee7177)`()` 

#### `public function `[`toggleLevel`](#dynsections_8js_1a19f577cc1ba571396a85bb1f48bf4df2)`(level)` 

#### `public function `[`toggleFolder`](#dynsections_8js_1af244da4527af2d845dca04f5656376cd)`(id)` 

#### `public function `[`toggleInherit`](#dynsections_8js_1ac057b640b17ff32af11ced151c9305b4)`(id)` 

#### `public `[`b`](#jquery_8js_1a2fa551895933fae935a0a6b87282241d)` `[`extend`](#jquery_8js_1a5fb206c91c64d1be35fde236706eab86)`({cssHooks:{opacity:{get:function(bw, bv){`[`if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bv){var e=[Z](#jquery_8js_1adc18d83abfd9f87d396e8fd6b6ac0fe1)(bw,"opacity","opacity");return e===""?"1":e}else{return bw.style.opacity}}}}, cssNumber:{fillOpacity:true, fontWeight:true, lineHeight:true, opacity:true, orphans:true, widows:true, zIndex:true, zoom:true}, cssProps:{"float":b.support.cssFloat?"cssFloat":"styleFloat"}, style:function(bx, bw, bD, by){[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(!bx||bx.nodeType===3||bx.nodeType===8||!bx.style){return}var bB, bC, bz=b.camelCase(bw), bv=bx.style, bE=b.cssHooks[bz];bw=b.cssProps[bz]||bz;[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bD!==[L](#jquery_8js_1a38ee4c0b5f4fe2a18d0c783af540d253)){bC=typeof bD;[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bC==="string"&&(bB=I.exec(bD))){bD=(+(bB[1]+1)*+bB[2])+parseFloat([b.css](#jquery_8js_1a89ad527fcd82c01ebb587332f5b4fcd4)(bx, bw));bC="number"}if(bD==null||bC==="number"&&isNaN(bD)){return}[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bC==="number"&&!b.cssNumber[bz]){bD+="px"}if(!bE||!("set"in bE)||(bD=bE.set(bx, bD))!==[L](#jquery_8js_1a38ee4c0b5f4fe2a18d0c783af540d253)){try{bv[bw]=bD}catch(bA){}}}else{[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bE &&"get"in bE &&(bB=bE.get(bx, false, by))!==[L](#jquery_8js_1a38ee4c0b5f4fe2a18d0c783af540d253)){return bB}return bv[bw]}}, css:function(by, bx, bv){var bw, e;bx=b.camelCase(bx);e=b.cssHooks[bx];bx=b.cssProps[bx]||bx;[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bx==="cssFloat"){bx="float"}if(e &&"get"in e &&(bw=e.get(by, true, bv))!==[L](#jquery_8js_1a38ee4c0b5f4fe2a18d0c783af540d253)){return bw}else{[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)([Z](#jquery_8js_1adc18d83abfd9f87d396e8fd6b6ac0fe1)){return [Z`](#jquery_8js_1adc18d83abfd9f87d396e8fd6b6ac0fe1)(by, bx)}}}, swap:function(bx, bw, by){var e={};for(var bv in bw){e[bv]=bx.style[bv];bx.style[bv]=bw[bv]}by.call(bx);for(bv in bw)`{bx.style[bv]=e[bv]}}})` 

#### `public `[`b`](#jquery_8js_1a2fa551895933fae935a0a6b87282241d)` `[`each`](#jquery_8js_1a871ff39db627c54c710a3e9909b8234c)`(function(bv, e){b.cssHooks`[`e]={get:function(by, bx, bw){var bz;[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bx){[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(by.offsetWidth!==0){return [p](#jquery_8js_1a2335e57f79b6acfb6de59c235dc8a83e)(by, e, bw)}else{b.swap(by, a7, function(){bz=[p](#jquery_8js_1a2335e57f79b6acfb6de59c235dc8a83e)(by, e, bw)})}return bz}}, set:function(bw, bx){[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bc.test(bx)){bx=parseFloat(bx);[if`](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bx >=0)`{return bx+"px"}}else{return bx}}}})` 

#### `public  `[`if`](#jquery_8js_1a9db6d45a025ad692282fe23e69eeba43)`(!b.support. opacity)` 

#### `public  `[`b`](#jquery_8js_1a2fa551895933fae935a0a6b87282241d)`(function(){`[`if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(!b.support.reliableMarginRight){b.cssHooks.marginRight={get:function(bw, bv){var e;b.swap(bw,{display:"inline-block"}, function(){[if](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)(bv){e=[Z`](#jquery_8js_1adc18d83abfd9f87d396e8fd6b6ac0fe1)(bw,"margin-right","marginRight")}else{e=bw.style.marginRight}})`;return e}}}})` 

#### `public  `[`if`](#jquery_8js_1a30d3d2cd5b567c9f31b2aa30b9cb3bb8)`(av.defaultView &&av.defaultView. getComputedStyle)` 

#### `public  `[`if`](#jquery_8js_1a2c54bd8ed7482e89d19331ba61fe221c)`(av.documentElement. currentStyle)` 

#### `public function `[`p`](#jquery_8js_1a2335e57f79b6acfb6de59c235dc8a83e)`(by,bw,bv)` 

#### `public  `[`if`](#jquery_8js_1a42cbfadee2b4749e8f699ea8d745a0e4)`(b.expr &&b.expr. filters)` 

#### `public function `[`convertToId`](#search_8js_1a196a29bd5a5ee7cd5b485e0753a49e57)`(search)` 

#### `public function `[`getXPos`](#search_8js_1a76d24aea0009f892f8ccc31d941c0a2b)`(item)` 

#### `public function `[`getYPos`](#search_8js_1a8d7b405228661d7b6216b6925d2b8a69)`(item)` 

#### `public function `[`SearchBox`](#search_8js_1a52066106482f8136aa9e0ec859e8188f)`(name,resultsPath,inFrame,label)` 

#### `public function `[`SearchResults`](#search_8js_1a9189b9f7a32b6bc78240f40348f7fe03)`(name)` 

#### `public function `[`setKeyActions`](#search_8js_1a98192fa2929bb8e4b0a890a4909ab9b2)`(elem,action)` 

#### `public function `[`setClassAttr`](#search_8js_1a499422fc054a5278ae32801ec0082c56)`(elem,attr)` 

#### `public function `[`createResults`](#search_8js_1a6b2c651120de3ed1dcf0d85341d51895)`()` 

#### `public function `[`init_search`](#search_8js_1ae95ec7d5d450d0a8d6928a594798aaf4)`()` 

#### `public  `[`if`](#svgpan_8js_1af5ea8bd8b0e968d48c903e56d0e3afd4)`(! window)` 

#### `public function `[`show`](#svgpan_8js_1aa8d9f2083cafa2af98efafed94901079)`()` 

Show the graph in the middle of the view, scaled to fit

#### `public function `[`init`](#svgpan_8js_1a898016c74bec720a57cce798a2ed4ee2)`(evt)` 

Register handlers

# namespace `BGCTools` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`BGCTools::ArrayExtensions`](#class_b_g_c_tools_1_1_array_extensions) | 
`class `[`BGCTools::Bag`](#class_b_g_c_tools_1_1_bag) | [Bag](#class_b_g_c_tools_1_1_bag) implemnetation: [https://algs4.cs.princeton.edu/13stacks/](https://algs4.cs.princeton.edu/13stacks/)
`class `[`BGCTools::GraphicExtensions`](#class_b_g_c_tools_1_1_graphic_extensions) | Set of extensions to image that allow for easy modification of the image's color.
`class `[`BGCTools::ListExtension`](#class_b_g_c_tools_1_1_list_extension) | Set of extensions for a list for easier use of ILists

# class `BGCTools::ArrayExtensions` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGCTools::Bag` 

[Bag](#class_b_g_c_tools_1_1_bag) implemnetation: [https://algs4.cs.princeton.edu/13stacks/](https://algs4.cs.princeton.edu/13stacks/)

: this class is okay but not perfect. My particular issue with it is 

#### Parameters
* `T`

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Bag`](#class_b_g_c_tools_1_1_bag_1a4b901d5e79f4e0583c73dad9a6d618b9)`(List< T > startingCleanList)` | Constructor method for bag with a list to build from
`public inline  `[`Bag`](#class_b_g_c_tools_1_1_bag_1a89ac5797042f2cd751f2617f2bf18169)`(T[] startingCleanList)` | Constructor method for a bag with an array to build from
`public inline void `[`Add`](#class_b_g_c_tools_1_1_bag_1a0f7cff173de78c67d296ac4d56f59729)`(T element)` | Add element to the bag
`public inline void `[`AddToBoth`](#class_b_g_c_tools_1_1_bag_1a49c7f19118849bfea3c6f92bd32138dd)`(T element)` | add element to clean list and current bag
`public inline void `[`Reset`](#class_b_g_c_tools_1_1_bag_1af3ca4a05860dc54d6f8d72fe87f3f98e)`()` | Rese tbag to have entire clean list
`public inline T `[`Pull`](#class_b_g_c_tools_1_1_bag_1a1740cd92fdd3d4320469a545a385f727)`(bool autoReset)` | Pull from the bag and reset if autoreset is set to true else receive default value.
`public inline bool `[`IsEmpty`](#class_b_g_c_tools_1_1_bag_1a4188795c44656cbbba7556ee502bc983)`()` | Returns whether or not the bag is empty

## Members

#### `public inline  `[`Bag`](#class_b_g_c_tools_1_1_bag_1a4b901d5e79f4e0583c73dad9a6d618b9)`(List< T > startingCleanList)` 

Constructor method for bag with a list to build from

#### Parameters
* `startingCleanList`

#### `public inline  `[`Bag`](#class_b_g_c_tools_1_1_bag_1a89ac5797042f2cd751f2617f2bf18169)`(T[] startingCleanList)` 

Constructor method for a bag with an array to build from

#### Parameters
* `startingCleanList`

#### `public inline void `[`Add`](#class_b_g_c_tools_1_1_bag_1a0f7cff173de78c67d296ac4d56f59729)`(T element)` 

Add element to the bag

#### Parameters
* `element`

#### `public inline void `[`AddToBoth`](#class_b_g_c_tools_1_1_bag_1a49c7f19118849bfea3c6f92bd32138dd)`(T element)` 

add element to clean list and current bag

#### Parameters
* `element`

#### `public inline void `[`Reset`](#class_b_g_c_tools_1_1_bag_1af3ca4a05860dc54d6f8d72fe87f3f98e)`()` 

Rese tbag to have entire clean list

#### `public inline T `[`Pull`](#class_b_g_c_tools_1_1_bag_1a1740cd92fdd3d4320469a545a385f727)`(bool autoReset)` 

Pull from the bag and reset if autoreset is set to true else receive default value.

#### Parameters
* `autoReset` 

#### Returns

#### `public inline bool `[`IsEmpty`](#class_b_g_c_tools_1_1_bag_1a4188795c44656cbbba7556ee502bc983)`()` 

Returns whether or not the bag is empty

#### Returns

# class `BGCTools::GraphicExtensions` 

Set of extensions to image that allow for easy modification of the image's color.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `BGCTools::ListExtension` 

Set of extensions for a list for easier use of ILists

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

Generated by [Moxygen](https://sourcey.com/moxygen)