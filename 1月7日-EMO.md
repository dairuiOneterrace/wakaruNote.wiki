# 做了什么

1. 之前在编辑界面等二级页面，sidebar的相关item不会active高亮。已修复。
2. 修改User信息时，Status会被传为“active”，其实应该是Active，已修复。
3. 掲示板管理界面外观
4. FAQ解答例外观

# 发现的问题

1. tinymce会自动添加tag，前端datatables显示的时候应该用jquery去掉。
2. 切换选项卡的时候，datatables的样式有变化


### MEMO：
删除不需要的邮件注册代码
```
//---------------------REGISTER & SEND MAIL---------------------//

// REGISTER PAGE
app.get("/register", authMiddleware, (req, res) => {
  return res.render("admin_register");
});

// 暗号化につかうキー
const APP_KEY = "wakaru-SECRET-KEY";
const APP_URL = "http://localhost:3000";

// メール送信設定
const transporter = nodemailer.createTransport({
  host: "smtp.ethereal.email",
  port: 587,
  secure: "",
  auth: {
    user: "alia.murazik@ethereal.email",
    pass: "c3SsYRQAJ61zTfH7vG",
  },
});

// バリデーション・ルール
const registrationValidationRules = [
  check("name").not().isEmpty().withMessage("この項目は必須入力です。"),
  check("email")
    .not()
    .isEmpty()
    .withMessage("この項目は必須入力です。")
    .isEmail()
    .withMessage("有効なメールアドレス形式で指定してください。"),
  check("password")
    .not()
    .isEmpty()
    .withMessage("この項目は必須入力です。")
    .isLength({ min: 8, max: 25 })
    .withMessage("8文字から25文字にしてください。")
    .custom((value, { req }) => {
      if (req.body.password !== req.body.passwordConfirmation) {
        throw new Error("パスワード（確認）と一致しません。");
      }

      return true;
    }),
];

app.post("/register", registrationValidationRules, function (req, res, next) {
  const errors = validationResult(req);

  if (!errors.isEmpty()) {
    // バリデーション失敗

    return res.status(422).json({ errors: errors.array() });
  }

  // バリデーション成功　get frontend データ
  const name = req.body.name;
  const email = req.body.email;
  const password = bcrypt.hashSync(req.body.password, bcrypt.genSaltSync(8));
  const birthday = req.body.birthday;
  const zip1 = req.body.zip1;
  const zip2 = req.body.zip2;
  const pref = req.body.pref;
  const muni = req.body.address1;
  const town = req.body.address2;
  const userstatus = req.body.userstatus;
  const usertype = req.body.usertype;

  // ユーザーデータを登録（仮登録）
  console.log(pref);
  console.log(muni);

  existUser
    .findOrCreate({
      where: { email: email },
      defaults: {
        email: email,
        password: password,
        username: name,
        birthday: birthday,
        postalcode: zip1 + zip2,
        pref: pref,
        muni: muni,
        town: town,
        status: userstatus,
        usertype: usertype,
      },
    })
    .then(([user]) => {
      if (user.emailVerifiedAt) {
        // すでに登録されている時
        return res.status(422).json({
          errors: [
            {
              value: email,
              msg: "すでに登録されています。",
              param: "email",
              location: "body",
            },
          ],
        });
      }

      // 本登録URLを作成
      const hash = crypto.createHash("sha1").update(user.email).digest("hex");
      const now = new Date();
      const expiration = now.setHours(now.getHours() + 1); // 1時間だけ有効
      let verificationUrl =
        req.get("origin") +
        "/verify/" +
        user.id +
        "/" +
        hash +
        "?expires=" +
        expiration;
      const signature = crypto
        .createHmac("sha256", APP_KEY)
        .update(verificationUrl)
        .digest("hex");
      verificationUrl += "&signature=" + signature;

      // 本登録メールを送信
      transporter.sendMail({
        from: "from@example.com",
        to: user.email,
        text:
          "以下のURLをクリックして本登録を完了させてください。\n\n" +
          verificationUrl,
        subject: "本登録メール",
      });

      return res.json({
        result: true,
      });
    });
});

//本登録メールに記載されているURLにアクセスされたときのページ
app.get("/verify/:id/:hash", (req, res) => {
  const userId = req.params.id;
  existUser.findByPk(userId).then((user) => {
    if (!user) {
      res.status(422).send("このURLは正しくありません。");
    } else if (user.emailVerifiedAt) {
      // すでに本登録が完了している場合

      // ログイン＆リダイレクト（Passport.js）
      req.login(user, () => res.redirect("/"));
    } else {
      const now = new Date();
      const hash = crypto.createHash("sha1").update(user.email).digest("hex");
      const isCorrectHash = hash === req.params.hash;
      const isExpired = now.getTime() > parseInt(req.query.expires);
      const verificationUrl = APP_URL + req.originalUrl.split("&signature=")[0];
      const signature = crypto
        .createHmac("sha256", APP_KEY)
        .update(verificationUrl)
        .digest("hex");
      const isCorrectSignature = signature === req.query.signature;

      if (!isCorrectHash || !isCorrectSignature || isExpired) {
        res
          .status(422)
          .send("このURLはすでに有効期限切れか、正しくありません。");
      } else {
        // 本登録
        user.emailVerifiedAt = new Date();
        user.save();
        console.log("新規ユーザー本登録完了！");

        // ログイン＆リダイレクト（Passport.js）
        req.login(user, () => res.redirect("/"));
      }
    }
  });
});

```