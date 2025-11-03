# 前言

随着信息技术的不断发展，医疗行业对信息管理的需求越来越高。电子病历管理系统作为医疗信息系统的重要组成部分，为医生和患者提供了便捷的病历管理方式。本项目是基于SSM（Spring、SpringMVC、MyBatis）框架开发的电子病历管理系统，旨在提高医疗行业的信息化管理水平。

# 内容介绍

本项目主要包括以下功能模块：病历信息管理、患者信息管理、医生信息管理、权限管理等。系统采用前后端分离的设计模式，前端使用Vue.js、JS和CSS3技术，后端采用Java语言和SSM框架。通过本项目，医生可以方便地录入、查询和修改病历信息，提高工作效率；同时，患者也能享受到更加便捷的医疗服务。

# 技术介绍

- 语言：Java
- 使用框架：Spring、SpringMVC、MyBatis
- 前端技术：JS、Vue、CSS3
- 开发工具：IDEA/Eclipse
- 数据库：MySQL 5.7/8.0
- 数据库管理工具：phpstudy/Navicat
- JDK版本：jdk1.8
- Maven：apache-maven 3.8.1-bin
- 前端环境：Node.Js 12\14\16

# 核心代码

以下是项目中的一部分核心代码，展示了如何使用MyBatis进行病历信息的查询：

```java
// Mapper接口
public interface MedicalRecordMapper {
    @Select("SELECT * FROM medical_record WHERE id = #{id}")
    MedicalRecord selectMedicalRecordById(@Param("id") int id);
}

// Service层
@Service
public class MedicalRecordService {
    @Autowired
    private MedicalRecordMapper medicalRecordMapper;

    public MedicalRecord getMedicalRecordById(int id) {
        return medicalRecordMapper.selectMedicalRecordById(id);
    }
}

// Controller层
@RestController
@RequestMapping("/medicalRecord")
public class MedicalRecordController {
    @Autowired
    private MedicalRecordService medicalRecordService;

    @GetMapping("/{id}")
    public Response getMedicalRecordById(@PathVariable("id") int id) {
        MedicalRecord medicalRecord = medicalRecordService.getMedicalRecordById(id);
        if (medicalRecord != null) {
            return new Response<>(medicalRecord);
        } else {
            return new Response<>(ErrorCode.RECORD_NOT_FOUND, "病历信息不存在");
        }
    }
}
```

# 免费源码获取

```
5000套系统成品在线演示视频，复制到流浪器： 
```
```
https://www.yuque.com/yuqueyonghux32e1j/kxdc9g/ad8oz3bamkxmay0e#Cxun
```
![下载](https://img12.360buyimg.com/ddimg/jfs/t1/339687/11/1349/28408/68ad865fF412d7877/adaa650483a100f2.jpg)

# 项目截图

![封面图片](https://img12.360buyimg.com/ddimg/jfs/t1/290768/35/11859/92432/68b494e2F72213a0b/a9ccb89cefc08ee8.jpg)

![介绍图片](https://img12.360buyimg.com/ddimg/jfs/t1/326236/31/13909/34003/68b494bbFfd12bde4/1c919c243a3ad922.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/327376/34/13725/40466/68b494bbFf9679aae/7570b479572acd1d.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/330302/1/6983/41041/68b494bcFc329ffd5/14e0507c6b891291.jpg)

![介绍图片](https://img12.360buyimg.com/ddimg/jfs/t1/336110/22/4156/46710/68b494bdF25a48931/5b917ac5817850c5.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/340265/26/4551/35104/68b494bdFd2847b78/01034b858f50cbf1.jpg)

![介绍图片](https://img12.360buyimg.com/ddimg/jfs/t1/337094/6/4599/41125/68b494beF2d58c061/e9e58f1652e80e70.jpg)

![介绍图片](https://img10.360buyimg.com/ddimg/jfs/t1/337750/8/4626/40365/68b494beF8fe1919c/ec388c37bf5be25f.jpg)

![介绍图片](https://img10.360buyimg.com/ddimg/jfs/t1/301480/28/16078/40160/68b494beF6a2f1f7d/acb0a8d447b88c69.jpg)

![介绍图片](https://img14.360buyimg.com/ddimg/jfs/t1/334828/4/7101/55518/68b494bfF6c5ea332/84775db33fb43099.jpg)

