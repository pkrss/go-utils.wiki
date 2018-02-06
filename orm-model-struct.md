sample model code :
```
import (
	"github.com/pkrss/go-utils/orm"
	custom "github.com/pkrss/go-utils/orm/fields"
)

type Menu struct {
	orm.BaseModel
	Id         int64             `json:"id"`
	Title      string            `json:"title"`                   
	Url        string            `json:"url"`                         
	ParentId   int64             `json:"parentId"`                     
	HtmlExt    custom.JsonbField `json:"htmlExt" orm:"null"`         
	UserRole   int               `json:"userRole"`                   
	OrderNum   int               `json:"orderNum"`                     
	CreateTime custom.JsonTime   `json:"createTime" orm:"auto_now_add"`
}

func (this *Menu) TableName() string {
	return "my_menu"
}
// func (this *Menu) IdColumn() string {
//	return "id"
//}

//func (this *Menu) FilterValue() {
//}

//func (this *Menu) SelSql() string {
//	return ""
//}
```

== fields tag ==

orm:"tag values split by ;"

- null: can null. default not null
- ro: read only. skip this field when update and insert.
- auto_now_add: like auto_now,but it effect only when first time.
- auto_now: used time now, ignore this field real value.


