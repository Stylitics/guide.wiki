Here are the classes you'll probably want to override with your brand's font styles, at the least:

.cs-widget-title
.cs-widget-item-name
.cs-widget-item-shop-link


Below are the full CSS styles that the widget writes to the page for reference in your desired customizations:

```
<style type="text/css">

.cs-widget-price{
  position: absolute;
  top: 6%;
  right: 6%;
  padding: 15px 10px;
  display: table;
  border-radius: 100%;
  background: pink;
}

.cs-widget-price-text{
  width: 100%;
  display: table-cell;
  vertical-align: middle;
  font-size: 0.825em;
  text-align: center;
  color: white;
  font-weight: bold;
}


.cs-widget-outfit:hover .cs-widget-mask:not(.mobile){
  opacity: 1;
}

.cs-widget-outfit:hover .static{
  background:none;
}


.cs-widget-corner-toggle {
  position: absolute;
  width: 22%;
  height: 22%;
  background-image: url(//widget.stylitics.com/cs_icon_list.png);
  background-size: contain;
  background-repeat: no-repeat;
  background-position: bottom;
  bottom: 0;
  right: 0;
  cursor: pointer;
  z-index: 8;
}


.cs-widget-viewBtn{
  position: relative;
  top: 50%;
  margin: 0px auto;
  width: 40%;
  border-radius: 10px;
  padding: 3%;
  background: #000;
  text-align: center;
  color: #EEE;
  font-family: "FuturaBook";
  font-size: 1em;
  cursor: pointer;
  -webkit-transform: translateY(-50%);
  -moz-transform: translateY(-50%);
  -ms-transform: translateY(-50%);
  -o-transform: translateY(-50%);
  transform: translateY(-50%);
}

.cs-widget-mask.mobile .cs-widget-ViewBtn {
  display: none;
}

.cs-widget-viewBtn:hover{
  background: rgba(255,20,147,1);
}

.cs-widget-item{
  width: 100%;
  background: white;
  height: 20%;
  pointer-events: none;
}

.cs-widget-item > a {
  pointer-events: auto;
}

.cs-widget-items{
  background: #FFF;
  height: 100%;
  overflow-y: auto;
}

.cs-widget-item-image{
  width: 17%;
  float: left;
  background-size: contain;
  display: inline-block;
  margin: 1.2% 2% 0 2%;
  background-repeat: no-repeat;
  background-position: center;
  border: thin #EEE solid;
}

.cs-widget-item-image:after{
  content: "";
  display: block;
  padding-bottom: 100%;
}

.cs-widget-item-name{
  padding-top: 2.2%;
  font-family: "FuturaBook";
  overflow: hidden;
  white-space: nowrap;
  text-align: left;
  text-overflow: ellipsis;
  font-size: 0.9em;
  float: right;
  vertical-align: top;
  width: 75%;
}

.click > .cs-widget-items > .cs-widget-item:first-child > .cs-widget-item-name{
  float: left;
  display: inline-block;
  width: 60%;
  margin-left: 3%;
}

.cs-widget-item-shop-link{
  font-family: "FuturaHeavy";
  font-size: 0.9em;
  line-height: 150%;
  width: 75%;
  float: right;
  text-align: left;
  text-decoration: underline;
  color: rgba(255,20,147,1);
  vertical-align: top;
}


.cs-widget-internal-title{
  font-family: "Arial";
  font-size: 26px;
  color: black;
  padding-top: 8px;
  font-weight: bold;
  padding-bottom: 10px;
  width: 98%;
  display:none;
  text-align: center;
  border-bottom: 1px #EEE solid;
}
</style>
```

