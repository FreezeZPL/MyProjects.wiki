1.创建对象
Hierarchy -> create -> 选择要创建的对象类型
2.为对象创建材质
Project -> create -> materials -> 拖动材质到对象上
3.为对象添加刚体组件(为对象附加刚体属性)
选择对象 -> Add Component -> physics -> Rigidbody
4.物体销毁    如：在物体出现3秒后销毁
 在start中 
    Destory(gameObject,3f)
5.根据轴名称获取轴位置信息
Input.GetAxis("Horizontal"); 
6. 创建物体 
var n = Transform.Instantiate(newObject, transform.position, transform.rotation); 
newObject为预定义物体，在unity中赋值，在定义时需声明为public 
7.为一个物体在指定方向附加力
 var fwd = transform.TransformDirection(Vector3.forward);
 n.GetComponent<Rigidbody>().AddForce(fwd*3500);  
8. 获取键盘键值
Input.GetButtonDown("Fire1") 
Input.GetKey(KeyCode.W) 
9. 视角的旋转及上下
transform.Rotate(0, -25 * Time.deltaTime, 0, Space.Self); 
transform.Translate(0, -2.5f * Time.deltaTime, 0);