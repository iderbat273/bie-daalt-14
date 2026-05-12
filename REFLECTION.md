# REFLECTION.md

## Reflection — Postman ба Newman ашигласан API Testing

Энэ лабораторийн ажлаар API testing бодит орчинд хэрхэн ажилладгийг илүү сайн ойлгосон. Өмнө нь би зөвхөн request явуулаад response зөв харагдаж байгаа эсэхийг гараар шалгадаг байсан. Харин энэ даалгаврын үеэр automated API testing илүү бүтэцтэй, найдвартай байдгийг ойлголоо. Postman collection, environment, variable болон Newman ашигласнаар integration testing болон CI workflow-ийн талаар практик туршлага авсан.

Надад хамгийн үнэ цэнэтэй санагдсан assertion бол status code болон schema/property assertion байсан. Status code assertion нь request амжилттай болсон эсэхийг хамгийн хурдан харуулдаг. Гэхдээ зөвхөн status code шалгах нь хангалтгүй гэдгийг ойлгосон. Schema болон property assertion нь response body дотор шаардлагатай өгөгдөл үнэхээр байгаа эсэхийг баталгаажуулдаг. Жишээ нь `id`, `title`, `userId` зэрэг property байгаа эсэхийг шалгах нь API contract зөв ажиллаж байгааг баталж өгсөн. Мөн response time assertion нь performance асуудлыг эрт илрүүлэхэд хэрэгтэй санагдсан.

Миний хийсэн хамгийн чухал negative test-ийн нэг нь `/posts/999999` гэсэн байхгүй ID-аар request явуулж 404 response шалгасан тест байсан. Negative test нь зөвхөн “амжилттай ажиллах” нөхцөлийг биш, алдаатай нөхцөлд систем хэрхэн хариулахыг шалгадаг учраас маш чухал юм байна гэдгийг ойлгосон. Энэ нь validation сул байгаа эсэхийг илрүүлэхэд тусалдаг. Мөн public API-ууд заримдаа documentation-оос өөрөөр ажиллаж болохыг анзаарсан.

Postman дээр ажиллаж байсан тест Newman дээр fail болсон тохиолдол надад гарсан. Эхэндээ Newman ажиллуулах үед `Invalid URI "http:///posts"` гэсэн алдаа гарч байсан. Үүнийг шалгаж үзэхэд exported environment file дотор `baseUrl` хоосон байснаас болсон гэдгийг олсон. Энэ нь Postman дээр локал утга хадгалагдсан байсан ч Newman зөвхөн export хийсэн JSON file-ийг ашигладаг болохыг ойлгуулсан. CI/CD орчинд environment file маш зөв тохируулах шаардлагатайг энэ алдаа надад харуулсан.

Token болон secret удирдахдаа environment variable ашигласан. JSONPlaceholder API authentication шаарддаггүй байсан ч environment file ашиглах нь аюулгүй байдлын зөв дадал гэдгийг ойлгосон. Ингэснээр API key эсвэл token-оо GitHub repository руу commit хийх эрсдэлээс хамгаалдаг.

Хэрэв API ирээдүйд өөрчлөгдвөл хамгийн эмзэг хэсэг нь response structure шалгадаг assertion-ууд байх гэж бодож байна. Жишээ нь `title` эсвэл `userId` гэсэн field өөрчлөгдвөл олон тест зэрэг fail болно. Үүнийг багасгахын тулд зөвхөн хамгийн чухал property-уудыг шалгах, reusable variable ашиглах, collection-оо folder-оор зөв зохион байгуулах хэрэгтэй гэж үзсэн.

Ерөнхийдөө энэ даалгавар надад integration testing, automated testing, environment management болон GitHub Actions ашигласан CI/CD workflow-ийн талаар бодит ойлголт өгсөн.
